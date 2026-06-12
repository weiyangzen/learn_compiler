# Research: sources/llvm-project/lldb/source/Protocol/MCP/Server.cpp

## Purpose
This file implements the MCP server facade, server registry file handling, tool and resource dispatch, and JSON serialization for `ServerInfo`.

## Important APIs and Data Structures
`ServerInfoHandle` owns the registry file lifetime and removes it on destruction. `ServerInfo::Write` writes a JSON file under the user's LLDB directory named with the process ID, and `ServerInfo::Load` scans that directory for `lldb-mcp-*.json` entries. `Server` manages tools, resource providers, accepted client instances, and request handlers for initialize, tools/list, tools/call, resources/list, and resources/read.

## Control Flow
`Server::Bind` creates an `MCPBinder`, binds method names to member handlers, and binds initialized notifications to logging. `Accept` binds a transport, installs disconnect/error callbacks, registers the message handler, and stores the transport/binder pair in `m_instances`. Tool calls validate the tool name, locate the registered tool, and call it with optional arguments. Resource reads try providers in order, consuming `UnsupportedURI` to continue and returning a protocol not-found error if none accept the URI.

## Dependencies
The implementation depends on LLDB host file APIs, `FileSystem`, `HostInfo`, MCP error/protocol/transport headers, LLVM filesystem helpers, JSON, error extras, signals, and process ID access through the platform headers included by the build environment.

## Integration Points
The server integrates with MCP transports and binders, external `Tool` implementations, and `ResourceProvider` implementations. Registry files let external clients discover running LLDB MCP server connection URIs.

## Risks
`ServerInfo::Load` assumes matching files contain valid JSON; a malformed stale file returns an error for the entire load. `ServerInfoHandle` move assignment does not remove a previous filename before overwrite, so callers should avoid assigning over a live handle. Resource provider order determines which provider handles overlapping URI schemes.

## Test/Build Signals
Tests should cover registry write/load/remove behavior, signal cleanup registration, method binding, accepted-client removal on disconnect, tool call success and missing-tool errors, resource-provider fallthrough on `UnsupportedURI`, and final `MCPError::kResourceNotFound` behavior.
