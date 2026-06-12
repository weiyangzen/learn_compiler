# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/JSONTransportTests.cpp

## Purpose
This file tests clangd's JSON-RPC transport implementation. It verifies standard `Content-Length` framing, delimited input style used by lit tests, pretty output formatting, input mirroring, replies, notifications, calls, LSP errors, cancellation errors, and EOF handling.

## Important APIs/Data Structures
- `newJSONTransport(FILE *, raw_ostream *, raw_ostream *, Pretty, JSONStreamStyle)` constructs the transport under test.
- `Transport::MessageHandler` is implemented by the local `Echo` server.
- `JSONTransportTest` owns input, output, and mirror buffers using `fmemopen` and `raw_string_ostream`.
- `Echo` implements `onNotify`, `onCall`, and `onReply`, echoing calls or converting selected methods into `LSPError`/`CancelledError`.
- `JSONStreamStyle::Standard` and `JSONStreamStyle::Delimited` select input parsing mode.

## Control Flow
Each test constructs an in-memory transport with serialized JSON-RPC messages, runs `T->loop(Echo)`, and compares the handler log, output stream, and mirrored input. `StandardDense` exercises dense production framing. `DelimitedPretty` parses `---`-delimited messages while still emitting standard framed output with pretty JSON. `EndOfFile` verifies incomplete sessions return an error unless a handler explicitly stops the loop.

## Dependencies
The file depends on `Protocol.h`, `Transport.h`, `support/Cancellation.h`, LLVM JSON/Error support through transitively included APIs, gtest/gmock, and C `FILE` APIs. The whole test body is skipped on Windows and older macOS versions because `fmemopen` is unavailable.

## Integration Points
The transport is the boundary between clangd's LSP server and byte streams. These tests protect message framing and handler dispatch semantics used by production server loops and lit-based integration tests.

## Risks
- Platform coverage is conditional, so regressions on skipped platforms need other coverage.
- Exact output strings include content lengths, JSON key order, and cancellation messages; serializer changes require coordinated updates.
- The `Echo` handler is intentionally small and does not cover every malformed-message path.

## Test/Build Signals
Passing tests confirm that JSON-RPC input is parsed, mirrored, dispatched, and serialized consistently in both supported stream styles. EOF failures are expected only when no handler terminates the loop.
