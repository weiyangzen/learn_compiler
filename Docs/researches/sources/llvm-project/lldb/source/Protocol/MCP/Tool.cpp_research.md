# Research: sources/llvm-project/lldb/source/Protocol/MCP/Tool.cpp

## Purpose
This file implements the base MCP `Tool` metadata behavior. Concrete tools inherit from this class and provide schemas/call behavior elsewhere.

## Important APIs and Data Structures
`Tool::Tool` stores the tool name and description. `Tool::GetDefinition` returns a `ToolDefinition` containing the name, description, and optional input schema returned by virtual `GetSchema`.

## Control Flow
Construction moves name and description into members. When the server lists tools, `GetDefinition` is called and conditionally attaches the schema if present.

## Dependencies
The implementation depends on `lldb/Protocol/MCP/Tool.h` and LLVM JSON value support through the header.

## Integration Points
`Server::AddTool`, `Server::ToolsListHandler`, and `Server::ToolsCallHandler` consume `Tool` instances. The metadata emitted here becomes the MCP `tools/list` response.

## Risks
The base implementation trusts derived classes to provide a valid JSON schema shape. Empty names or descriptions are not rejected here; server-side call handling rejects only empty call names.

## Test/Build Signals
Tests should verify tool definitions include name and description, omit absent schemas, include present schemas unchanged, and remain stable when consumed by `tools/list`.
