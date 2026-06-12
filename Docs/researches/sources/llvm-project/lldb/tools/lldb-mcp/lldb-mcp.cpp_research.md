# Research: sources/llvm-project/lldb/tools/lldb-mcp/lldb-mcp.cpp

## Purpose
This executable connects stdio to an LLDB Model Context Protocol server, launching `lldb -O "protocol start MCP"` when no server is already available.

## Important APIs/Data Structures
Important functions are `driverPath`, `launch`, `loadOrStart`, `forwardIO`, `connectAndForwardIO`, and `main`. It uses `ServerInfo`, `MainLoop`, `Socket`, `NativeFile`, `ProcessLaunchInfo`, `SystemLifetimeManager`, and LLDB host filesystem/environment APIs.

## Control Flow
`main` initializes LLDB common services, wraps stdin/stdout as `IOObject`s, loads or starts a single MCP server, installs interrupt handling, connects to the server URI, registers read handlers in both directions, and runs the main loop until EOF, error, or interrupt.

## Dependencies
It depends on LLDB Host, FileSystem, Socket, MainLoop, Protocol MCP server metadata, SystemInitializerCommon, and LLVM error/init/signal utilities. Windows uses binary mode for stdin/stdout.

## Integration Points
It integrates with the LLDB driver via `LLDB_EXE_PATH` or the sibling `lldb` executable and with MCP clients through stdio forwarding.

## Risks
`loadOrStart` currently rejects multiple running MCP servers and has a fixed 30-second timeout. URI parsing and protocol-mode handling must match what `ServerInfo::Load` records.

## Test/Build Signals
Signals include `lldb-mcp` build, successful server discovery/start, bidirectional forwarding over stdin/stdout, and correct behavior on EOF or interrupt.
