# Research: sources/llvm-project/lldb/include/lldb/Protocol/MCP/MCPError.h

## Purpose
Declares LLVM error types for Model Context Protocol failures in LLDB.

## Important APIs/Data Structures
`MCPError` derives from `llvm::ErrorInfo`, stores a message and MCP/JSON-RPC error code, exposes `getMessage`, `log`, and `convertToErrorCode`, and defines constants for resource-not-found and internal-error. `UnsupportedURI` is a separate `ErrorInfo` carrying an unsupported URI.

## Control Flow
Protocol handlers create these errors when a request cannot be satisfied. Transport descriptor code later converts `llvm::Error` into MCP `Error` response objects by reading the converted error code and message.

## Dependencies
Depends on LLVM `Error` support and `std::string`.

## Integration Points
Integrated by MCP resource/tool/server handlers and by `Transport.h` error conversion.

## Risks
Error-code mapping controls what clients see. If an error converts to an unexpected `std::error_code`, clients may receive nonstandard response codes. Messages should be concise but diagnostic enough for LLM/tool self-correction.

## Test/Build Signals
Build signals include JSON conversion declarations matching implementation files and successful compilation of lldb-mcp clients/servers. Runtime signals are initialize, tools/list, tools/call, resources/list, resources/read, JSON-RPC error responses, and transport logging.
