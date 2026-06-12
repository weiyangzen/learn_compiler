# Research: sources/llvm-project/clang-tools-extra/clangd/Transport.h

## Purpose
`Transport.h` defines clangd's abstract message transport for LSP/JSON-RPC communication and factory declarations for standard JSON and optional XPC transports.

## Important APIs/data structures
`Transport` declares `notify()`, `call()`, `reply()`, and `loop()`. Nested `Transport::MessageHandler` declares `onNotify()`, `onCall()`, and `onReply()`. `JSONStreamStyle` selects standard Content-Length framing or delimited test framing, and `newJSONTransport()` constructs the JSON transport.

## Control flow
Clangd sends outbound notifications, calls, and replies through a `Transport`. For inbound messages, clangd passes a `MessageHandler` to `loop()`, and the transport invokes callbacks until the handler returns false or the connection fails.

## Dependencies
The interface depends on clangd feature configuration, LLVM JSON values, LLVM errors/expected values, raw streams, C `FILE*` input, and optionally `CLANGD_BUILD_XPC`.

## Integration points
This is the boundary between `ClangdLSPServer` and concrete IO mechanisms. The fuzzer uses delimited JSON transport, normal clangd uses JSON-RPC over standard streams, and macOS builds may expose XPC.

## Risks
Thread-safety guarantees are narrow: sends are not concurrent, but sends may overlap reads or handler execution. `loop()` implementations must stop immediately when a handler returns false. Input uses C `FILE*` to avoid signal/EINTR stream pitfalls.

## Test/build signals
Build signals are JSON transport linkage and optional XPC factory availability. Runtime signals include correct request/reply IDs, graceful exit on handler shutdown, and framing compatibility with LSP clients or delimited tests.
