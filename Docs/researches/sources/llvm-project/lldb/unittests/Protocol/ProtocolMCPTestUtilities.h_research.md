# Research: sources/llvm-project/lldb/unittests/Protocol/ProtocolMCPTestUtilities.h

## Purpose
This header provides GoogleTest diagnostic printers for MCP protocol message types.

## Important APIs/Data Structures
It defines inline `PrintTo` overloads for `Request`, `Response`, `Notification`, and `Message`. Printing uses `toJSON` and `llvm::formatv`; `Message` dispatches through `std::visit`.

## Control Flow
When GoogleTest/GoogleMock needs to render an MCP value in assertion output, argument-dependent lookup finds these `PrintTo` functions and formats the protocol object as JSON.

## Dependencies
Dependencies include `lldb/Protocol/MCP/Protocol.h`, LLVM `formatv`, LLVM JSON, GoogleTest, `<ostream>`, and `<variant>`.

## Integration Points
The printers support both MCP serialization tests and server tests, making failed comparisons readable as JSON payloads.

## Risks
The helpers depend on `toJSON` correctness; if serialization is itself broken, diagnostics may mirror that broken representation. They are test-only and do not validate protocol semantics.

## Test/Build Signals
Successful compilation signals that all MCP message variants have JSON conversion support suitable for test diagnostics.
