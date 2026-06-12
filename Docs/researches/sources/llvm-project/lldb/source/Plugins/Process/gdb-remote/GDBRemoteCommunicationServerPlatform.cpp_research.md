# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServerPlatform.cpp

## Purpose

`GDBRemoteCommunicationServerPlatform.cpp` implements the platform-side gdb-remote server used to launch and manage debugserver/lldb-server instances, answer platform process queries, provide path completion, expose signal metadata, and maintain spawned-process cleanup. It is not the per-inferior LLGS debugger loop; it is the platform service that brokers process launch and debugserver endpoint discovery.

## Important APIs and Data Structures

The constructor registers handlers for packets such as `qC`, `qGetWorkingDir`, `qLaunchGDBServer`, `qQueryGDBServer`, `qKillSpawnedProcess`, `qProcessInfo`, `qPathComplete`, `QSetWorkingDir`, and `jSignalsInfo`. It also registers an interrupt packet handler that converts interrupt receipt into a `Status` error and sets the interrupt flag.

`LaunchGDBServer` prepares a `ProcessLaunchInfo` for `m_debugserver_path`, prevents a separate process group, sets a monitor callback, and starts debugserver either by domain socket path or by a shared TCP fd. Spawned pids are tracked through `AddSpawnedProcess`, `SpawnedProcessIsRunning`, `KillSpawnedProcess`, and `DebugserverProcessReaped`.

Other important methods are `Handle_qLaunchGDBServer`, `Handle_qQueryGDBServer`, `Handle_qKillSpawnedProcess`, `Handle_qProcessInfo`, `Handle_qPathComplete`, `Handle_qGetWorkingDir`, `Handle_QSetWorkingDir`, `Handle_qC`, `Handle_jSignalsInfo`, `LaunchProcess`, `GetDomainSocketDir`, `GetDomainSocketPath`, and `SetPendingGdbServer`.

## Control flow

When a platform client sends `qLaunchGDBServer`, the handler parses optional `host` and `port` fields but ignores the client-provided endpoint. It calls `LaunchGDBServer`, then responds with the debugserver pid and either the configured TCP port or a hex-encoded domain socket name. If sending the response fails, it attempts to interrupt the launched server.

`LaunchGDBServer` first validates the debugserver executable path. With TCP and no accepted fd, it returns success without launching because the server will be launched after the TCP connection is accepted. With non-TCP transport it allocates a unique domain socket path and launches debugserver using that URL. With a valid shared fd it requires TCP and launches debugserver against the fd.

`qQueryGDBServer` returns JSON for a pending server endpoint, escaped for gdb-remote transfer. `qKillSpawnedProcess` validates ownership of the pid, then `KillSpawnedProcess` sends `SIGTERM`, waits in short intervals, escalates to `SIGKILL`, and checks whether the reaper removed the pid from `m_spawned_pids`.

`LaunchProcess` launches the command stored in `m_process_launch_info`, installs the reaper callback if missing, prints launch information, and adds the child pid to the spawned set. `qProcessInfo` consumes the pid in `m_process_launch_info`, looks it up through `Host::GetProcessInfo`, and formats a debugserver-style process response. Working-directory and path-completion packets directly use LLVM filesystem and LLDB command completion helpers.

## Dependencies

The implementation uses LLDB host APIs (`Host`, `HostInfo`, `ConnectionFileDescriptor`, `FileAction`, `Socket`, `ProcessLaunchInfo`), platform utilities (`CommandCompletions`, `UnixSignals`, `TildeExpressionResolver`, `UriParser`), protocol formatting (`StreamGDBRemote`, `StringExtractorGDBRemote`, `CreateProcessInfoResponse_DebugServerStyle`), logging (`LLDBLog`, `Log`), LLVM support (`FileSystem`, `JSON`, `Threading`), and standard threading/signal headers.

## Integration points

This file integrates platform packets with the local operating system. It starts the configured debugserver binary, coordinates socket names and TCP ports with platform clients, exposes process info after launch, and provides filesystem conveniences expected by LLDB remote-platform clients. It relies on monitor callbacks from `Host::LaunchProcess` to reap spawned pids, and it uses `m_pending_gdb_server_socket_name` to publish an already-created server endpoint.

## Risks

Spawned-process tracking assumes the monitor callback fires promptly; otherwise `KillSpawnedProcess` may report a process as still running even after a signal. `qLaunchGDBServer` ignores client host/port fields, which is intentional here but can surprise callers expecting explicit port selection. Domain socket path creation uses a temp directory or `LLDB_DEBUGSERVER_DOMAINSOCKET_DIR`, so permissions, cleanup, and path length can affect launch. `qC` reports a process id despite comments noting that process id should be queried through `qProcessInfo`.

## Test/Build Signals

Build signals include successful linkage with host launch, socket, JSON, command completion, and signal APIs. Test signals should cover launching debugserver over TCP and domain sockets, querying pending servers, killing spawned pids, reaper cleanup, working-directory get/set failures, hex-encoded path completion with special characters, process-info formatting, and `jSignalsInfo` JSON payload shape.
