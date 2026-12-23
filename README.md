# httpd

An HTTP/1.1 server written in [sysl](https://github.com/sysl-lang/sysl), as a library with a request
handler and as a program: sockets, timers and tasks from
[kairos](https://github.com/sysl-lang/kairos)'s libuv driver, and parsing from
[llhttp](https://github.com/sysl-lang/llhttp). One task accepts; each connection is one task that
reads, parses, has the handler answer and decides when the connection ends.

It does keep-alive and pipelining. llhttp is fed whatever each read returned, so a request split
across reads is assembled across them, and several pipelined requests in one read are answered in
order, in one write.

## Using it

```hocon
requires {
  os    = true
  heap  = true
  posix = true
}

dependencies {
  httpd  { git = "github.com/sysl-lang/httpd", version = "0.2.0" }
  kairos { git = "github.com/sysl-lang/kairos", version = "0.1.21", features = [uv] }
}
```

libuv is found with pkg-config, so it has to be installed.

```sysl
import sh.sysl.httpd.{serve, on_signal, text, response, Request, Response}
import sh.sysl.httpd.{AddressInUse, Failed}
import sh.sysl.kairos.event_loop
import sh.sysl.kairos.uv.uv
import sh.sysl.libuv
import sh.sysl.libuv.ip4

async answer(r: &Request) -> Response
    if r.path == "/hello"
        return text(s"hello, ${r.param("name").unwrap_or("you")}\n")

    response(404)

main()
    val io = uv()
    val lp = event_loop(io)
    var port = 8080

    val srv = loop
        serve(io, lp, ip4("127.0.0.1", port).expect("an address"), answer) match
            Ok(s) -> break s
            Err(AddressInUse) -> port += 1
            Err(Failed(e)) -> panic(s"cannot listen: $e")

    on_signal(srv, libuv.SIGINT).expect("a SIGINT watcher")
    println(s"http://127.0.0.1:${srv.port()}/")
    lp.run()
```

A port of 0 has the kernel choose one, and `srv.port()` says which. On macOS an address and the
wildcard are different addresses: a server on `127.0.0.1` can start beside another program on
`0.0.0.0` with the same port, and that is not `AddressInUse`.

### The request

| member | what it is |
|---|---|
| `method`, `target`, `minor` | as they were sent; `minor` is the HTTP/1.x version |
| `path`, `query` | the target's two halves, still percent-encoded |
| `decoded_path` | the path decoded, or `None`. It may hold a `..`, a `/` or a NUL that was escaped: check this one before opening a file by it |
| `param(name)` | a query parameter, decoded |
| `header(name)`, `headers` | the first header of that name in any case, and all of them in order |
| `body` | the whole body, as bytes |

### The answer

`response(status, body)` is an answer with no headers of its own, `text(body, status)` is
`text/plain`, and `.header(name, value)` adds one. The server writes `Content-Length` and
`Connection` itself; a handler's `Connection: close` ends the connection after the answer. `HEAD`,
204 and 304 are sent no body. An answer that cannot be sent safely, such as one with a line break in a
header value, goes out as an empty 500.

### A handler that waits

A handler is anything of type `&Fn(&Request) -> Task[Response]`: an `async` function, or a closure
calling one with more arguments. It may `await` for as long as it likes, and other connections are
answered meanwhile. This is a long poll that answers once `version` moves past the one the client has:

```sysl
struct Site
    version: int

async poll(lp: &Loop[Uv], site: &Site, seen: int) -> Response
    for i in 0..<250
        if site.version != seen then return text(site.version.to_string())
        await lp.sleep(millis(100))

    response(204)
```

**A client that goes away while its handler waits has the handler's task dropped**, which runs its
`defer`s. A client that has only closed its sending half looks the same to a server and may still be
reading, so the handler first gets `half_close_grace` to finish. Requests the client sends during the
wait are kept, up to 64 KiB, and answered in order. Past that the server stops reading until the
handler is done, and learns that the client has gone only by writing to it.

### Settings

`serve`'s last argument is a `Config`, whose fields all have defaults: `Config(body_limit = 65536)`.

| field | default | |
|---|---|---|
| `request_timeout` | 10 s | to send a whole request, counted from the end of the previous answer |
| `body_limit` | 1 MiB | |
| `head_limit` | 8 KiB | |
| `max_connections` | 10,000 | |
| `half_close_grace` | 1 s | for a waiting handler once the client has closed its sending half |
| `shutdown_grace` | 10 s | for the requests being answered when `shutdown` is called |

`serve` has the process ignore `SIGPIPE`, which a client that hangs up while it is being answered
raises, and which would otherwise end the program.

`srv.shutdown()` stops accepting and lets the requests being answered finish; `on_signal` does it for
a signal. A server with long polls wants a short `shutdown_grace`, or a handler that looks at
`srv.stopping`. `srv.stop()` waits for nothing.

`Expect: 100-continue`, upgrades to other protocols and streamed bodies are not supported.

## The program

```
sysl build .
./httpd 8080 static
```

`httpd [port] [root]`: the port defaults to 8080 and the root to `static`. SIGINT or SIGTERM shuts it
down gracefully. It is `bin/httpd.sysl` over the handler in `sh/sysl/httpd/demo`.

### Its routes

| route | answer |
|---|---|
| `GET /` | `Hello, world!` |
| `GET /static/<file>` | the file from the root directory, read on libuv's thread pool; 404 if it is missing, or if the name holds a `/` or starts with `.` |
| `POST /echo` | the request body |
| `GET /sleep?ms=N` | `slept`, after an `await lp.sleep(N ms)`; N is 0 to 60000 |

A wrong method gets 405 and any other path gets 404.

## What it refuses, and how it ends

| case | answer |
|---|---|
| a request not complete within the request timeout (10 s), counted from the end of the previous answer | 408, then close |
| a body over the limit (1 MiB), declared or chunked | 413, then close |
| a head over 8 KiB | 431, then close |
| a malformed request | 400, with llhttp's reason as the body, after the good requests before it |
| a connection over the cap (10,000) | 503, then close |
| SIGINT / SIGTERM | the listener and every idle connection close at once; a connection that is answering finishes its answer, says `Connection: close`, and then closes, or is closed at the end of the shutdown grace (the program sets 61 s, longer than any `/sleep`). The loop ends when the last one has |

A client that disappears mid-answer only ends its own task: the failed write returns, and the
task's `defer` takes the connection out of the server's table and closes it.

## Testing

```
sysl test .
```

Each test starts a server in process on a port the kernel chooses, and drives it with clients that are
kairos tasks on the same loop. The clients write raw bytes and compare the exact bytes that come back.
The library's tests cover what a handler is given and what is sent for its answer, handlers that wait,
clients that leave, a taken port and shutting down. The demo's cover every route, chunked bodies,
keep-alive against `Connection: close`, HTTP/1.0, pipelined requests split at every byte boundary, a
request sent a byte at a time, and every case in the table above.

One test is marked ignore. It needs a sysl fix, because the read `lp.timeout` gives up on is released
too late.

## Against C

The baseline is a minimal C server built on the same libuv and the same llhttp, compiled with
`clang -O2`. It serves `GET /` and `/sleep` only. The sysl server is built at `optimization = "2"`.
The load generator is `oha` (`-z 8s`), with keep-alive and everything on one machine: an Apple M5
Pro (18 cores, 64 GB) on macOS 26.6.2, measured 2026-10-13 with sysl 0.1.0-alpha.11, kairos 0.1.1,
llhttp 0.2.0 and libuv 1.x from Homebrew.

| route | connections | sysl req/s | C req/s | sysl / C | sysl p50 | C p50 | sysl p99 | C p99 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `GET /` | 1 | 31,243 | 31,619 | 0.99 | 0.029 ms | 0.029 ms | 0.078 ms | 0.073 ms |
| `GET /` | 64 | 154,085 | 180,105 | 0.86 | 0.40 ms | 0.35 ms | 0.62 ms | 0.57 ms |
| `GET /` | 512 | 149,976 | 199,305 | 0.75 | 3.46 ms | 2.51 ms | 4.37 ms | 4.87 ms |
| `/sleep?ms=10` | 1 | 90 | 90 | 1.00 | 11.12 ms | 11.12 ms | 11.22 ms | 11.21 ms |
| `/sleep?ms=10` | 64 | 5,501 | 5,741 | 0.96 | 11.64 ms | 11.41 ms | 11.96 ms | 11.89 ms |
| `/sleep?ms=10` | 512 | 35,735 | 47,516 | 0.75 | 14.32 ms | 10.73 ms | 16.21 ms | 12.03 ms |

At 512 connections a profile of `GET /` is mostly `write` and `read` system calls. What sysl adds
on top is mostly `malloc` and `free`: a fresh slice for every read (zeroed and then copied), and the
strings that build each answer. Over two 60-second runs of `GET /` at 512 connections (about 17
million requests), resident memory stayed flat during each run: 61.9 MB, then 69.5 MB. Most of that
is libuv's 64 KiB read buffer for each open connection.

Neither requests nor connections leak: a build with `SYSL_COUNT_ALLOCS=1` ends with the same 5 counted
allocations live after 100 connections as after 1,000.

## License

ISC
