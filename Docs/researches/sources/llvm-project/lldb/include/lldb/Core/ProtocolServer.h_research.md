# Research: sources/llvm-project/lldb/include/lldb/Core/ProtocolServer.h

## Purpose
`ProtocolServer.h` declares a plugin interface for LLDB protocol servers. It abstracts named server protocols that can be started/stopped and expose their listening socket.

## Important APIs/Data Structures
`ProtocolServer` derives from `PluginInterface`. Static APIs include `GetOrCreate`, `Terminate`, and `GetSupportedProtocols`. `Connection` bundles a `Socket::SocketProtocol` and connection name. Virtual APIs are `Start`, `Stop`, and `GetSocket`.

## Control Flow
Clients query or create a server by protocol name, start it with a socket protocol/name pair, use `GetSocket` to inspect the active socket, and stop or globally terminate protocol servers when done.

## Dependencies
The header depends on `PluginInterface`, host `Socket`, protocol-server callback typedefs, and LLVM error/string/vector types.

## Integration Points
Protocol server implementations register through `PluginManager` and can back debugger remoting or service endpoints managed by LLDB.

## Risks
Start/stop return `llvm::Error`, so callers must consume or propagate errors. `GetSocket` returns a raw pointer whose lifetime is owned by the server implementation.

## Test/Build Signals
Tests should cover supported protocol enumeration, creation by name, start/stop error propagation, socket availability, and plugin termination cleanup.
