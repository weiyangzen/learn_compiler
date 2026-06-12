# Research: sources/llvm-project/lldb/tools/lldb-server/lldb-platform.cpp

## Purpose
This file implements the `lldb-server platform` subcommand, a remote platform server that accepts LLDB platform connections and spawns gdbserver instances for debugging sessions.

## Important APIs/Data Structures
Important functions are `parse_listen_host_port`, `save_socket_id_to_file`, `ListenGdbConnectionsIfNeeded`, `AcceptGdbConnectionsIfNeeded`, `client_handle`, `spawn_process`, `GetDebugserverPath`, and `main_platform`. Important types include `PlatformOptTable`, `GDBRemoteCommunicationServerPlatform`, `Socket`, `TCPSocket`, `SharedSocket`, and `MainLoop`.

## Control Flow
`main_platform` parses options, configures logging, builds inferior args, resolves debugserver path, handles child socket mode when `--child-platform-fd` is present, otherwise opens platform and optional gdb listener sockets, writes socket ids, accepts platform clients, spawns child platform handlers, accepts gdb connections, and runs the main loop.

## Dependencies
It depends on LLDB Host sockets/process launch, gdb-remote platform server code, filesystem/URI utilities, POSIX domain sockets where enabled, and shared server logging.

## Integration Points
The mode is dispatched from `lldb-server.cpp`, launches `lldb-server platform --child-platform-fd` children, and spawns debugserver/lldb-server gdbserver processes for actual debugging.

## Risks
Socket handoff and child process lifecycle are complex. TCP and Unix-domain paths diverge. In single-client mode, main-loop termination depends on child process monitoring and handle cleanup.

## Test/Build Signals
Signals include `lldb-server platform --help`, TCP and Unix listener startup, socket-file output, single-client exit, `--server` multi-client behavior, and gdbserver spawn/handoff tests.
