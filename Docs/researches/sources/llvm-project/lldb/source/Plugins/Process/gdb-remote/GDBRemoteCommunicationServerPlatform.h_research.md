# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteCommunicationServerPlatform.h

## Purpose

`GDBRemoteCommunicationServerPlatform.h` declares the platform service variant of the gdb-remote communication server. Its role is to accept platform packets, launch debugserver processes, track spawned pids, and expose a small set of host/platform operations to a remote LLDB client.

## Important APIs and Data Structures

`GDBRemoteCommunicationServerPlatform` derives from `GDBRemoteCommunicationServerCommon`. Public APIs include the constructor, virtual destructor, `LaunchProcess`, `SetInferiorArguments`, `LaunchGDBServer`, and `SetPendingGdbServer`.

The key state fields are `m_debugserver_path`, `m_socket_protocol`, `m_spawned_pids_mutex`, `m_spawned_pids`, `m_gdbserver_port`, and `m_pending_gdb_server_socket_name`. Packet handlers declared in the protected section cover launching/querying/killing gdbservers, process info, path completion, current working directory, current thread/process query, and signal information.

Private helpers include `KillSpawnedProcess`, `SpawnedProcessIsRunning`, `AddSpawnedProcess`, `DebugserverProcessReaped`, `GetDomainSocketDir`, and `GetDomainSocketPath`. Copy and assignment are deleted to avoid duplicating server state and process ownership tracking.

## Control flow

The constructor initializes immutable launch configuration and registers packet handlers in the implementation. Platform packet handling routes through the declared `Handle_*` methods. Launch-oriented packets update `m_process_launch_info` inherited from the common base, spawn debugserver or inferior processes, and then insert pids into `m_spawned_pids`. Reaper callbacks remove pids from that set. Socket helpers centralize the decision of where local domain sockets are created.

## Dependencies

This header depends on `GDBRemoteCommunicationServerCommon`, LLDB `Socket`, `FileSpec`, `Args`, pid types, `Status`, and LLVM `Error`. It also uses standard `map`, `mutex`, `optional`, and `set`; `map` is included here even though this header's visible members use `set` rather than `map`.

## Integration points

The class is consumed by platform-server startup code that knows the debugserver path, socket protocol, and gdbserver port. It integrates with clients through gdb-remote packet handlers and with host process management through implementation methods that call `Host::LaunchProcess`, `Host::Kill`, and process monitor callbacks.

## Risks

The header exposes a narrow but stateful process-management contract. Incorrect synchronization around `m_spawned_pids` could cause kill/query races. `m_pending_gdb_server_socket_name` is optional, so callers of query behavior must handle the unset state. Because `m_debugserver_path` and `m_socket_protocol` are const after construction, runtime reconfiguration requires constructing a new server instance.

## Test/Build Signals

Build signals include ABI compatibility with `GDBRemoteCommunicationServerCommon` and correct override of `LaunchProcess`. Tests should instantiate the server with TCP and non-TCP protocols, verify packet handler behavior through the implementation, and exercise spawned pid insertion/removal paths under launch and kill scenarios.
