# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/PlatformAndroidRemoteGDBServer.h

## Purpose
This header declares the Android-specific remote gdb-server platform adapter that manages ADB port forwarding around LLDB remote platform and process connections.

## Important APIs/data structures
`PlatformAndroidRemoteGDBServer` derives from `platform_gdb_server::PlatformRemoteGDBServer`. It overrides `ConnectRemote`, `DisconnectRemote`, `ConnectProcess`, `LaunchGDBServer`, and `KillSpawnedProcess`. It declares `DeleteForwardPort` and `MakeConnectURL` for forwarding management. State includes `m_device_id`, `m_port_forwards`, and optional `m_socket_namespace`.

## Control flow
The public connection APIs parse or rewrite user-facing remote URLs, while protected launch and kill APIs hook process lifecycle events to create or delete port forwards. Copy construction and assignment are deleted so forwarding state is not accidentally duplicated.

## Dependencies
The header depends on `PlatformRemoteGDBServer.h`, `AdbClient.h`, STL `map`, `optional`, and `utility`. It uses LLDB process IDs, process smart pointers, debugger, target, and status types through LLDB headers.

## Integration points
This class is owned by `PlatformAndroid` as the remote platform implementation. Its socket namespace type comes directly from `AdbClient`, and its inherited gdb-server APIs provide the platform protocol after local ADB forwarding is established.

## Risks
Forwarding state is keyed by PID, with PID zero reserved for lldb-platform and fake PIDs used for external gdbservers in the implementation. Incorrect key management can leak or delete the wrong forward. The optional socket namespace must be set consistently with parsed URL schemes.

## Test/build signals
Compilation validates the dependency on the gdb-server platform plugin. Tests should exercise lifecycle cleanup and ensure subclasses cannot be copied accidentally. Mocking ADB interactions through implementation seams would allow deterministic connection URL tests.
