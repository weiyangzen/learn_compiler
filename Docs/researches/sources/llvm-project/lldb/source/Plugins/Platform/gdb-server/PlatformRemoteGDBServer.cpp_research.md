# Research: sources/llvm-project/lldb/source/Plugins/Platform/gdb-server/PlatformRemoteGDBServer.cpp

## Purpose
Implements LLDB's generic remote platform over the gdb-remote protocol, including connection management, remote process launch/attach, filesystem operations, shell commands, signal metadata, and pending debug-server discovery.

## Important APIs/data structures
`PlatformRemoteGDBServer`, `GDBRemoteCommunicationClient`, `ConnectRemote`, `DisconnectRemote`, `LaunchProcess`, `DebugProcess`, `Attach`, `LaunchGDBServer`, `KillSpawnedProcess`, file operation overrides, `RunShellCommand`, `GetRemoteUnixSignals`, `MakeUrl`, and `ConnectToWaitingProcesses`.

## Control flow
Plugin initialization registers the platform. `ConnectRemote` parses a single URL, opens the gdb-remote connection, queries host information, and caches architecture/OS/hostname data. Launch/debug flows either ask the platform server to start a process directly or launch a per-process gdbserver and connect a `gdb-remote` process plugin to it. Attach follows a similar path for existing PIDs. File, user/group, shell, and signal calls translate LLDB platform APIs into gdb-remote packets.

## Dependencies
Depends on `GDBRemoteCommunicationClient`, `ProcessGDBRemote`, `Args`, `ProcessLaunchInfo`, `ProcessAttachInfo`, `FileSpec`, `UnixSignals`, `UserIDResolver`, MD5 utilities, and LLDB plugin-manager registration.

## Integration points
This is the platform side of remote debugging for servers that expose platform packets. It coordinates with the `gdb-remote` process plugin, target creation, platform file transfer, remote shell execution, and debugger commands waiting for spawned debug servers.

## Risks
Protocol capability differences can make operations partially available. URL construction must preserve IPv6/host/path semantics. Launch failure cleanup must kill spawned remote stubs. Signal-string storage is global and mutex-protected, so lifetime and concurrency are visible risks.

## Test/build signals
Useful signals include plugin registration for `remote-gdb-server`, successful `platform connect`, process launch/attach through gdb-remote, remote file command behavior, and tests that exercise packet fallbacks when the server lacks optional capabilities.
