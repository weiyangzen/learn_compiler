# Research: sources/llvm-project/lldb/source/Commands/CommandObjectProtocolServer.cpp

## Purpose
Implements `protocol-server`, a multiword command for starting, stopping, and querying LLDB protocol servers such as MCP-style services registered through `ProtocolServer`.

## Important APIs/Data Structures
- `CommandObjectProtocolServerStart`, `Stop`, and `Get` implement the subcommands.
- `ProtocolServer::GetOrCreate`, `GetSupportedProtocols`, `Start`, `Stop`, and `GetSocket` are the core backend APIs.
- `URI::Parse` and `Socket::GetProtocolAndMode` validate connection strings.
- `ProtocolServer::Connection` carries socket protocol and listener name.

## Control Flow
`start` requires a protocol argument, defaults the connection to `listen://[localhost]:0`, parses the URI, verifies that the socket mode is accept/listen style, builds a connection descriptor, starts the server, then prints listening URIs from the socket. `stop` resolves the protocol server and calls `Stop`. `get` resolves the server, requires an active socket, and prints listener URIs. The multiword constructor registers `start`, `stop`, and `get`.

## Dependencies
Uses `ProtocolServer`, `PluginManager` inclusion for command option context, `Socket`, `URI`, `CommandInterpreter`, `CommandReturnObject`, and LLVM formatting/join helpers. Option metadata is included through `LLDB_OPTIONS_mcp`, although the local command classes do not expose custom option objects in this file.

## Integration Points
Integrates LLDB command handling with the process-wide protocol server registry. The start command exposes transport selection through LLDB connection URI syntax and reports socket-provided listener addresses for clients to connect.

## Risks
URI validation is strict: only accept/listen modes are allowed, and malformed connection specs fail early. Unsupported protocol errors depend on the completeness of `ProtocolServer::GetSupportedProtocols`. The default host/port behavior binds dynamically and may surprise callers expecting a stable port unless they read the printed listener URI.

## Test/Build Signals
Tests should cover missing protocols, unsupported protocols, malformed URI strings, Unix-domain versus TCP listener naming, successful start/get/stop, and querying an inactive server. Build coverage should catch drift in `Socket::ProtocolModePair` and `ProtocolServer::Connection` APIs.
