# Research: sources/llvm-project/lldb/unittests/DAP/ProtocolBaseTest.cpp

## Purpose
This test validates `protocol::String` JSON serialization for normal strings and strings containing invalid trailing UTF-8 bytes. It ensures DAP base protocol strings are sanitized before JSON output.

## Important APIs/data structures
The file uses `lldb_dap::protocol::String`, `llvm::json::parse`, `llvm::json::Value`, and `lldb_private::PrettyPrint`.

## Control flow
The test iterates over input/expected-JSON pairs, parses the expected JSON, assigns the raw input to a protocol string, pretty-prints both values, and compares the normalized JSON representation.

## Dependencies
It depends on `Protocol/ProtocolBase.h`, test utility pretty printing, LLVM JSON parsing, LLVM error matchers, and gtest.

## Integration points
`protocol::String` is a foundational type for DAP requests, responses, events, and nested protocol objects. Sanitization prevents invalid UTF-8 from producing invalid JSON sent to clients.

## Risks
The test covers one invalid byte sequence case and does not exercise embedded NULs, invalid bytes in the middle of strings, or deserialization behavior.

## Test/build signals
Passing tests signal that protocol string serialization remains JSON-safe. Failures can indicate changes in sanitization policy or JSON formatting.
