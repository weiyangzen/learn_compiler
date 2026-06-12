# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/Tool.h

## Purpose
Declares MCP tools for executing LLDB commands and listing debugger sessions.

## Important APIs and Data Structures
Defines `CommandTool` with `Call` and `GetSchema`, and `DebuggerListTool` with `Call`. Both derive from `lldb_protocol::mcp::Tool` and return `CallToolResult` objects.

## Control Flow
The MCP server calls each tool with protocol arguments. `CommandTool` also exposes an input schema, while `DebuggerListTool` returns a text list without an argument schema.

## Dependencies
Depends on MCP protocol/tool headers, LLVM errors and JSON, and optional values.

## Integration Points
Integrates with `ProtocolServerMCP::Extend`, letting MCP clients discover debuggers and run LLDB commands remotely.

## Risks
The command tool surface is powerful and the implementation notes that command filtering is not implemented. Schema changes must remain compatible with MCP clients.

## Test/Build Signals
Build signals include override compatibility with MCP `Tool`. Tests should call both tools with valid and invalid arguments and inspect result text plus `isError` behavior.
