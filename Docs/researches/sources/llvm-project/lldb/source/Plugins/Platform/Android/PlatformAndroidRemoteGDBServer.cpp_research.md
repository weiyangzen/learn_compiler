# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/PlatformAndroidRemoteGDBServer.cpp

## Purpose
This file implements the Android wrapper around LLDB's remote gdb-server platform. It translates Android platform and process connection URLs into local TCP URLs by creating ADB port forwards to remote TCP ports or remote Unix sockets.

## Important APIs/data structures
Important functions include `ForwardPortWithAdb`, `DeleteForwardPortWithAdb`, `FindUnusedPort`, destructor cleanup, `LaunchGDBServer`, `KillSpawnedProcess`, `ConnectRemote`, `DisconnectRemote`, `DeleteForwardPort`, `MakeConnectURL`, and `ConnectProcess`. `g_remote_platform_pid` aliases the platform server as PID zero. `m_port_forwards` maps process identifiers to local forwarded ports. `m_socket_namespace` records abstract or filesystem Unix socket forwarding.

## Control flow
`ConnectRemote` parses the user URL, extracts a device ID from a non-localhost hostname, records socket namespace from `unix-connect` or `unix-abstract-connect`, optionally uses `ANDROID_PLATFORM_LOCAL_PORT`, builds a forwarded local URL with `MakeConnectURL`, replaces the user argument, then delegates to `PlatformRemoteGDBServer::ConnectRemote`. `LaunchGDBServer` asks the remote gdb client to launch on loopback, optionally uses `ANDROID_PLATFORM_LOCAL_GDB_PORT`, and creates a local forwarding URL. `ConnectProcess` handles externally started gdbservers by assigning descending fake PIDs and forwarding before delegating. Forwarded ports are removed on disconnect, kill, explicit deletion, and destruction.

## Dependencies
The file depends on `ConnectionFileDescriptor`, `TCPSocket`, `UriParser`, LLDB logging/status utilities, and `AdbClient` from the Android platform area. It depends on the inherited `PlatformRemoteGDBServer` behavior for actual remote platform and process connection handling.

## Integration points
`PlatformAndroid` creates this class as its remote platform. ADB forwarding bridges LLDB's local `connect://127.0.0.1:<port>` URLs to Android-side lldb-platform or gdbserver endpoints. Environment variables provide deterministic local port selection for platform and gdbserver connections.

## Risks
There is a race between selecting an unused local port and installing the ADB forward; the code retries five times. `std::stoi` on environment variables can throw for invalid values. Socket forwarding requires a parsed namespace; missing namespace for remote socket names returns an error. Destructor cleanup attempts deletion but cannot report failures to callers.

## Test/build signals
Tests should cover TCP forwarding, Unix abstract/filesystem forwarding, explicit local port environment variables, retry behavior on occupied ports, cleanup on failed connect, fake PID mapping for `ConnectProcess`, and forwarding deletion on disconnect or kill. Build signals include successful linkage against the gdb-server platform plugin and host socket support.
