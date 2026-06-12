# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolBase.cpp

## Purpose
This file implements JSON serialization, parsing, and equality for the base DAP message envelope types: requests, responses, events, strings, and error bodies.

## Important APIs/Data Structures
- `MessageType` parses `request`, `response`, and `event` type strings.
- `protocol::String` serializes with UTF-8 validation/fixing.
- `Request`, `Response`, and `Event` convert to/from JSON envelopes.
- `ResponseMessage` maps known failure strings such as `cancelled` and `notStopped`.
- `ErrorMessage` and `ErrorResponseBody` model structured DAP error details.
- `Message` is a `std::variant<Request, Response, Event>`.

## Control Flow
Parsing starts by mapping the top-level `type`, then dispatches to the matching envelope parser. Request parsing requires non-empty `command` and non-zero `seq`; response parsing requires command, seq, request sequence, success, optional message, and raw body; event parsing requires non-empty event name. Raw `arguments` and `body` values are copied into optionals without schema-level interpretation here.

## Dependencies
The file depends on `ProtocolBase.h`, LLVM `StringSwitch`, JSON, and error-handling utilities. It does not depend on LLDB target APIs.

## Integration Points
This is the transport-level contract used by request dispatch, response construction, and event sending. Higher-level protocol request/type files parse the raw argument/body values declared here.

## Risks
`mapRaw` uses `std::move(*E)` from a value inside a JSON object pointer, which effectively copies/moves from a const-like source depending on overload behavior and should be treated carefully if LLVM JSON internals change. Assertions require calculated sequence numbers to be replaced before serialization. Unknown non-empty response messages are preserved as strings.

## Test/Build Signals
Tests should cover valid and invalid envelopes, unknown message types, empty commands/events, predefined and arbitrary response messages, raw body preservation, UTF-8 fixing, and variant dispatch. Build coverage is protocol-core only.
