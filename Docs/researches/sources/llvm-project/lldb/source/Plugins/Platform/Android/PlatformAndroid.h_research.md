# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/PlatformAndroid.h

## Purpose
This header declares `PlatformAndroid`, LLDB's Android-specific platform class layered on top of `PlatformLinux`.

## Important APIs/data structures
`PlatformAndroid` derives from `platform_linux::PlatformLinux`. Public APIs include plugin lifecycle functions, `DebuggerInitialize`, `CreateInstance`, `ConnectRemote`, `GetFile`, `PutFile`, `GetSdkVersion`, `GetRemoteOSVersion`, `DisconnectRemote`, `GetDefaultMemoryCacheLineSize`, and `FindProcesses`. Protected overrides include `GetCacheHostname`, `DownloadModuleSlice`, `DownloadSymbolFile`, and `GetLibdlFunctionDeclarations`. It defines `AdbClientUP`, virtual `GetAdbClient`, `GetPropertyPackageName`, virtual `GetSyncService`, and stores `m_device_id` plus cached `m_sdk_version`.

## Control flow
Platform selection and connection setup are routed through the inherited `Platform` interface. After a successful remote connection, Android-specific methods use the device ID as the cache hostname and ADB selector. File, symbol, module-slice, and process discovery operations call into ADB or sync service helpers before falling back to inherited Linux behavior where appropriate.

## Dependencies
The header depends on `Plugins/Platform/Linux/PlatformLinux.h`, `AdbClient.h`, and standard memory/string headers. It also depends on LLDB platform abstractions such as `Args`, `FileSpec`, `ModuleSP`, `Process`, `ProcessInstanceInfoMatch`, and `ProcessInstanceInfoList` through included base headers.

## Integration points
The virtual ADB factories are test seams and extension points. The class integrates with the Android remote gdb-server platform through the implementation's `m_remote_platform_sp`, with generated Android properties through `GetPropertyPackageName`, and with module download code through `DownloadModuleSlice` and `DownloadSymbolFile`.

## Risks
The class stores connection-specific device state in `m_device_id`; stale state must be cleared on disconnect. `m_sdk_version` is cached and reset only on disconnect. Since it derives from Linux, incorrect platform selection could route generic Linux triples into Android behavior or vice versa if triple matching changes.

## Test/build signals
Header conformance is exercised by compiling `PlatformAndroid.cpp`. Behavioral tests should subclass or mock `GetAdbClient` and `GetSyncService` to validate file transfer, property, SDK, and process lookup paths without a real ADB server.
