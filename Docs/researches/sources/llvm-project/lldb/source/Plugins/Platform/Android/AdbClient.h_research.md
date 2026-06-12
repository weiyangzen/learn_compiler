# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/AdbClient.h

## Purpose
This header declares the Android ADB client abstractions used by LLDB platform code for device communication, port forwarding, shell commands, and file synchronization.

## Important APIs/data structures
`AdbClient` defines `UnixSocketNamespace` for abstract and filesystem Unix sockets, `DeviceIDList`, static `ResolveDeviceID`, constructors with and without a device ID, `GetDeviceID`, TCP and Unix-socket `SetPortForwarding`, `DeletePortForwarding`, `Shell`, virtual `ShellToFile`, and `Connect`. Private methods cover device-scoped messages, message-stream reads, and shell execution. `AdbSyncService` declares `SetupSyncConnection`, virtual `PullFile`, `PushFile`, `Stat`, `IsConnected`, and `GetDeviceId`, with private sync request/header/chunk helpers and command wrappers.

## Control flow
The public API separates ordinary ADB host commands (`AdbClient`) from sync-mode file operations (`AdbSyncService`). Callers construct an object for a resolved device, connect to the ADB server, select the device when needed, then issue shell, forward, or sync operations. Sync operations are wrapped through `ExecuteCommand`, which currently directly invokes the requested implementation.

## Dependencies
The header depends on `lldb/Utility/Status.h`, LLVM `Expected`/`Error`, C++ chrono, function, list, memory, string, and vector. `FileSpec` is forward-declared. The connection member uses `std::unique_ptr<Connection>`; `Connection` is available through LLDB forward declarations included by the surrounding build.

## Integration points
`PlatformAndroid` owns `AdbClientUP` and creates `AdbSyncService` instances through virtual factories, allowing tests or subclasses to override ADB behavior. `PlatformAndroidRemoteGDBServer` consumes `AdbClient::UnixSocketNamespace` when forwarding Unix-domain gdbserver sockets through ADB.

## Risks
The constructor can initiate connection behavior, so object creation can have I/O side effects. The sync service owns one connection and exposes `IsConnected`, but the declared `ExecuteCommand` does not imply retry or reconnection. Callers must provide valid POSIX-style `FileSpec` paths for remote operations.

## Test/build signals
Header-level build coverage requires consumers to compile with LLDB connection forward declarations and `FileSpec` definitions. Unit seams are the virtual `ShellToFile`, `PullFile`, `PushFile`, `Stat`, and factory methods in `PlatformAndroid`.
