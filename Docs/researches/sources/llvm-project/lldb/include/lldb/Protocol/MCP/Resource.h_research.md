# Research: sources/llvm-project/lldb/include/lldb/Protocol/MCP/Resource.h

## Purpose
Declares the abstract provider interface for MCP resources.

## Important APIs/Data Structures
`ResourceProvider` has virtual `GetResources() const` returning visible resource descriptors and `ReadResource(StringRef uri) const` returning `Expected<ReadResourceResult>`.

## Control Flow
The MCP server asks every provider for descriptors during `resources/list`, and routes `resources/read` to providers until one handles the URI or returns an error.

## Dependencies
Depends on `Protocol.h` and standard vector support.

## Integration Points
Integrated by `Server` through `AddResourceProvider`; concrete providers expose LLDB state or files as MCP-readable resources.

## Risks
Provider ordering and URI ownership matter if multiple providers can match the same URI. Errors should distinguish unsupported URI from internal read failure so the server can continue or report accurately.

## Test/Build Signals
Build signals include JSON conversion declarations matching implementation files and successful compilation of lldb-mcp clients/servers. Runtime signals are initialize, tools/list, tools/call, resources/list, resources/read, JSON-RPC error responses, and transport logging.
