# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/ProtocolServerMCP.cpp

## Purpose
Implements the MCP protocol server plugin, including registration, socket listening, client transport acceptance, tool/resource extension, server-info publishing, and shutdown.

## Important APIs and Data Structures
Key functions are `Initialize`, `Terminate`, `CreateInstance`, `Extend`, `AcceptCallback`, `Start`, and `Stop`. It registers `CommandTool`, `DebuggerListTool`, and `DebuggerResourceProvider`, creates `Transport` objects for clients, and writes a `ServerInfo` handle for discovery.

## Control Flow
`Start` creates a socket for the requested protocol, listens, registers accept callbacks with `MainLoop`, obtains listening URIs, writes server info, constructs the MCP server, extends it, marks running, stores accept handles, and launches the main-loop thread. Accept callbacks wrap the socket in an MCP transport and pass it to `Server::Accept`. `Stop` flips running under a mutex, schedules loop termination, joins the loop thread, clears accept handles, removes server info, and releases listener/server state.

## Dependencies
Depends on `PluginManager`, MCP `Server`, `Resource.h`, `Tool.h`, host logging, LLVM thread naming, string joining, and socket/main-loop support.

## Integration Points
Connects LLDB protocol-server plugin registration with MCP clients, LLDB command tools, debugger resources, and discovery through `ServerInfo::Write`.

## Risks
There is a typo in the not-running error text, and `Stop` returning an error for an already-stopped destructor path must be consumed. Shutdown depends on successfully adding a pending callback to avoid a join hang. Client-count updates are not separately locked inside `AcceptCallback` beyond main-loop serialization.

## Test/Build Signals
Tests should validate plugin registration, `Start` failures for socket/listen/server-info errors, duplicate start, stop cleanup, accept transport creation, extension contents, and terminate behavior when base protocol termination reports errors.
