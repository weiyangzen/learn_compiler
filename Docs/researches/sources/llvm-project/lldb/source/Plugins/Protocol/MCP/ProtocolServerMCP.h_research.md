# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/ProtocolServerMCP.h

## Purpose
Declares the MCP protocol server plugin, including socket listener ownership, main-loop state, client accept handles, and server metadata.

## Important APIs and Data Structures
Important APIs are `Start`, `Stop`, plugin lifecycle methods, `CreateInstance`, `GetSocket`, and virtual `Extend`. Data members include `MainLoop`, listener socket, accept handles, `std::thread` for the loop, mutex, client count, `lldb_protocol::mcp::Server`, and `ServerInfoHandle`.

## Control Flow
Callers create the protocol server through the plugin manager, call `Start` with a connection spec, and later call `Stop`. `Extend` is called during start to add server-specific tools and resource providers.

## Dependencies
Depends on `ProtocolServer`, `MainLoop`, `Socket`, MCP `Server`, LLVM errors/string refs, mutexes, threads, and vectors.

## Integration Points
Integrates LLDB's protocol-server abstraction with the MCP transport/server implementation and exposes the listening socket through `GetSocket`.

## Risks
Thread lifecycle and stop idempotence are sensitive: the destructor consumes stop errors, and `Stop` returns an error when not running. Tests may override `Extend`, so changes to its signature or visibility affect unit tests.

## Test/Build Signals
Build signals include override compatibility with `ProtocolServer`. Runtime tests should cover start, duplicate start, stop, duplicate stop, socket URI publishing, client accept, and extension registration.
