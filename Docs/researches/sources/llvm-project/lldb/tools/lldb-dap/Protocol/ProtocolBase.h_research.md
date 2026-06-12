# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/ProtocolBase.h

## Purpose
This header declares the base DAP protocol envelope types and shared string/error aliases used by lldb-dap protocol objects.

## Important APIs/Data Structures
- `Id` and `kCalculateSeq` define message sequence handling.
- `String` wraps `std::string` and guarantees UTF-8-safe serialization via `toJSON`.
- `Request`, `Response`, and `Event` represent DAP envelopes.
- `ResponseMessage` enumerates predefined response message tokens.
- `ErrorMessage` and `ErrorResponseBody` model structured errors.
- `Message` is a variant of request, response, and event.
- `EmptyArguments` and `VoidResponse` are common request-handler aliases.

## Control Flow
The header defines data layout and inline string operations. Runtime flow is parse an incoming JSON message into `Message`, dispatch request bodies with typed protocol structures, then serialize responses/events with assigned sequence numbers.

## Dependencies
It depends on LLVM `StringRef`, `Error`, JSON, raw streams, and C++ string/variant/optional/map utilities.

## Integration Points
All protocol request, event, and type headers build on this base. Request handlers use `VoidResponse` for acknowledgement-only operations and `EmptyArguments` for commands without arguments.

## Risks
`String` has many implicit conversions, which make call sites convenient but can hide copies or overload surprises. `kCalculateSeq` must not leak to serialized messages. Error-message variables use `std::map<String, String>`, so ordering is stable but depends on `String` comparison semantics.

## Test/Build Signals
Tests should validate string conversion, envelope JSON round trips, equality, and sequence-number assertion expectations. Build coverage includes all protocol translation units.
