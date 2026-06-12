# Research: sources/llvm-project/lldb/include/lldb/Target/RemoteAwarePlatform.h

## Purpose
`RemoteAwarePlatform.h` defines a `Platform` base class that automatically forwards many platform operations to an associated remote platform when connected. It is intended for platform implementations that can operate locally but should delegate filesystem, process, OS, and shell operations to a remote instance such as `PlatformRemoteGDBServer`.

## Important APIs/Data Structures
`RemoteAwarePlatform` inherits `Platform` and stores `lldb::PlatformSP m_remote_platform_sp`. It overrides executable/module resolution, file open/close/read/write/size/existence/symlink/unlink/directory/permission/MD5/UUID retrieval, remote working directory access, remote OS/build/kernel/architecture queries, shell command execution, hostname/user/environment lookup, connection state, process info/search, process connection, launch, kill, and waiting-process connection.

## Control Flow
Each override typically checks whether a remote platform is connected and delegates when possible; otherwise it falls back to base or local platform behavior in the implementation file. The class centralizes remote forwarding so derived platform classes do not duplicate boilerplate.

## Dependencies
The header depends on `Platform.h`, `optional`, and broad platform-related LLDB types including `ModuleSpec`, `FileSpec`, `File`, `Status`, `UUID`, `ArchSpec`, `Environment`, `ProcessInstanceInfo`, `ProcessLaunchInfo`, `Debugger`, `Target`, and timeout types.

## Integration Points
Platform subclasses that need remote awareness derive from this class. It integrates with remote gdb-server platforms, target module resolution, process launch/attach/connect flows, and debugger commands that access remote files or shell commands.

## Risks
Forwarding semantics must be consistent: operations should not accidentally run locally when the user expects remote behavior, or vice versa. File descriptor IDs returned by remote platforms must be routed back to the same remote platform. Connection state and remote platform lifetime must be handled before delegation.

## Test/Build Signals
Tests should cover each forwarded operation in connected and disconnected states, especially file descriptor lifetimes, remote working directory, module resolution, process launch/kill/search, shell command output/status/signals, and OS/architecture queries.
