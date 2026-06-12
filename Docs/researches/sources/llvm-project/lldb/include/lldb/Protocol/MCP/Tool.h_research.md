# Research: sources/llvm-project/lldb/include/lldb/Protocol/MCP/Tool.h

## Purpose
Declares the abstract base class for MCP tools exposed by LLDB.

## Important APIs/Data Structures
`Tool` stores a name and description, requires subclasses to implement `Call(const ToolArguments &)`, provides a default object JSON schema through `GetSchema`, builds a `ToolDefinition`, and exposes `GetName`.

## Control Flow
Server registration stores concrete tools by name. `tools/list` calls `GetDefinition`; `tools/call` finds the tool and invokes `Call` with parsed arguments, returning `CallToolResult` or an error.

## Dependencies
Depends on `Protocol.h`, LLVM `Error` and JSON support, and `std::string`.

## Integration Points
Integrated by `Server` as the extension point for LLDB actions callable from MCP clients.

## Risks
Tool schemas must accurately describe accepted arguments or clients will call tools incorrectly. Tool-level failures should usually be represented inside `CallToolResult` with `isError`, not as protocol errors, unless dispatch itself failed.

## Test/Build Signals
Build signals include JSON conversion declarations matching implementation files and successful compilation of lldb-mcp clients/servers. Runtime signals are initialize, tools/list, tools/call, resources/list, resources/read, JSON-RPC error responses, and transport logging.
