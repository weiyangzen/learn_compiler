# Research: sources/llvm-project/lldb/include/lldb/Protocol/MCP/Server.h

## Purpose
Declares the LLDB MCP server, request handlers, registration points for tools/resources, and disk-backed server-info records.

## Important APIs/Data Structures
`Server` owns name/version, log callback, active transport/binder clients, `StringMap` of tools, and resource providers. It exposes `AddTool`, `AddResourceProvider`, and `Accept`; protected handlers cover initialize, tools list/call, and resources list/read. `ServerInfo` serializes a connection URI to/from files, and `ServerInfoHandle` removes tracked files on destruction or `Remove`.

## Control Flow
A caller creates a server, registers tools/resources, and accepts an `MCPTransport`. `Bind` connects method names to handlers. Handler results are returned as `llvm::Expected` and serialized by the transport layer. Server-info write/load lets external clients discover connection details.

## Dependencies
Depends on LLDB `MainLoop`, MCP protocol/resource/tool/transport headers, LLVM string maps, JSON, errors, formatting, signal support, and standard map/memory/string/vector.

## Integration Points
This is the orchestration point for lldb-mcp. It integrates transport I/O, JSON-RPC binding, capability reporting, tool invocation, resource enumeration, and discovery metadata.

## Risks
Transport ownership is keyed by raw `MCPTransport *` in `m_instances`, so lifetime and map erasure must be precise. Tool names must be unique in `StringMap`. Server-info files need cleanup on crashes or move assignment. Handler errors must be protocol-level only when appropriate.

## Test/Build Signals
Build signals include JSON conversion declarations matching implementation files and successful compilation of lldb-mcp clients/servers. Runtime signals are initialize, tools/list, tools/call, resources/list, resources/read, JSON-RPC error responses, and transport logging.
