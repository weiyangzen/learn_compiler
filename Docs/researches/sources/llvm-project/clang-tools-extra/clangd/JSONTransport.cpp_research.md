# Research: sources/llvm-project/clang-tools-extra/clangd/JSONTransport.cpp

## Purpose
This file implements clangd's JSON-RPC transport over streams. It serializes outgoing notifications, calls, and replies, reads incoming LSP messages in standard header-delimited or lit-test delimiter mode, parses JSON, and dispatches to `Transport::MessageHandler`.

## Important APIs/Data Structures
`JSONTransport` derives from `Transport` and implements `notify()`, `call()`, `reply()`, and `loop()`. It owns input `FILE*`, output stream, optional input mirror stream, pretty-print flag, stream style, and a reusable output buffer. Helpers `encodeError()` and `decodeError()` translate between LLVM errors, `CancelledError`, `LSPError`, and JSON-RPC error objects. `readLine()`, `readStandardMessage()`, and `readDelimitedMessage()` implement framing.

## Control Flow
Outgoing messages are built as JSON-RPC objects, formatted into `OutputBuffer`, sent with `Content-Length`, flushed, and logged. `loop()` repeatedly checks shutdown/error/EOF, reads a raw message, installs crash reporting with the raw JSON, parses it, logs it, and dispatches through `handleMessage()`. `handleMessage()` validates `jsonrpc: "2.0"`, distinguishes responses by absence of `method`, routes errors/results to `onReply()`, calls with IDs to `onCall()`, and notifications to `onNotify()`.

## Dependencies
The file depends on `Transport.h`, `Protocol.h` for `LSPError`, clangd cancellation/shutdown/logging/crash-reporting support, LLVM JSON, and C `FILE` I/O. It uses `retryAfterSignalUnlessShutdown()` to tolerate interrupted reads unless shutdown is requested.

## Integration Points
`newJSONTransport()` is the factory used by clangd server setup. Standard mode is the real LSP framing path, while delimited mode supports lit-style tests with `---` separators and comment lines. Errors returned by typed handlers ultimately flow through `reply()` and `encodeError()`.

## Risks
Malformed framing causes the loop to end or log protocol errors; a missing or zero `Content-Length` is treated as a warning and failure. Very large advertised content lengths are refused above 1 GiB. Header parsing only recognizes `Content-Length: ` exactly and ignores other headers. Delimited mode is test-oriented and can return an empty JSON document at EOF, producing parse diagnostics.

## Test/Build Signals
Tests should cover notifications, requests, responses, error replies, cancellation error codes, malformed JSON, duplicate/missing/oversized content length, interrupted reads, shutdown, and delimited test streams. Build signals include changes to `Transport`, `LSPError`, `CancelledError`, or LLVM JSON formatting APIs.
