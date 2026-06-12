# Research: sources/llvm-project/lldb/include/lldb/Host/JSONTransport.h

## Purpose
Declares a generic JSON protocol transport framework with IO-backed transports, HTTP-delimited and newline-delimited framing, and a typed request/event/response binder.

## Important APIs/Data Structures
Error types `TransportUnhandledContentsError`, `InvalidParams`, and `MethodNotFound`; template `JSONTransport`; `IOTransport`; `HTTPDelimitedJSONTransport`; `JSONRPCTransport`; `Reply`, `OutgoingRequest`, `OutgoingEvent`; and `Binder` with request/event binding, outgoing calls, error, and disconnect handlers.

## Control Flow
`IOTransport` registers an input object with `MainLoop`, reads bytes into a buffer, parses complete raw messages using the selected framing, converts JSON into protocol variants, and dispatches to a handler. `Binder` maps incoming methods to typed callbacks, tracks pending outgoing responses by ID, serializes params/results, and uses `ReplyOnce` to ensure every request is answered exactly once.

## Dependencies
Uses `MainLoop`, `IOObject`, `Status`, LLDB forward types, LLVM unique functions, strings, JSON support, errors, formatting, atomics, mutexes, optionals, variants, and optional C++20 concepts.

## Integration Points
Supports LLDB JSON-based protocols over arbitrary `IOObject` streams, including debug adapter or JSON-RPC style clients.

## Risks
Framing errors can leave unhandled buffered contents at EOF. Binder callbacks run under a recursive mutex and must avoid deadlocks. Missing response IDs, double replies, no replies, and invalid params are explicitly guarded but still protocol-breaking.

## Test/Build Signals
Tests should cover HTTP content-length framing, newline JSON-RPC framing, partial reads, EOF with remaining buffer, invalid JSON/params, missing method, outgoing request response matching, disconnect/error handlers, and `ReplyOnce` invariants.
