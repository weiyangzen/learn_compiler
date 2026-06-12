# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/PlatformAndroid.cpp

## Purpose
This file implements LLDB's Android platform plugin by specializing Linux platform behavior with ADB connection handling, Android file transfer, SDK detection, oat/odex symbol generation, process-name supplementation, and Android-specific dynamic-loader declarations.

## Important APIs/data structures
Key APIs are `Initialize`, `Terminate`, `CreateInstance`, `DebuggerInitialize`, `ConnectRemote`, `GetFile`, `PutFile`, `DownloadModuleSlice`, `DisconnectRemote`, `GetSdkVersion`, `DownloadSymbolFile`, `GetRemoteOSVersion`, `GetLibdlFunctionDeclarations`, `GetAdbClient`, `GetPropertyPackageName`, `GetRunAs`, `FindProcesses`, and `GetSyncService`. `PluginProperties` holds generated `PlatformAndroidProperties` and exposes the global `package-name` setting. `g_android_default_cache_size` is `2048`, matching the intended ADB packet fit.

## Control flow
Initialization registers `remote-android` after initializing `PlatformLinux`; Android hosts can become the host platform. `CreateInstance` accepts forced creation or architecture triples with PC vendor and Android environment, with host-only fallback for unspecified vendor/environment. `ConnectRemote` parses the connect URL, extracts a device ID from the hostname when not `localhost`, connects through Linux remote behavior, then resolves the device ID through ADB. `GetFile` first tries ADB sync `Stat` and `PullFile`; if mode is zero or sync fails, it falls back to `run-as` plus shell `cat`. `PutFile` uses sync push. `DownloadModuleSlice` uses normal file download for offset zero or shell `dd` for nonzero zip/APK slices. `GetSdkVersion` shells `getprop ro.build.version.sdk` and caches the parsed integer. `FindProcesses` broadens remote matching, supplements zygote/app_process entries from `/proc/PID/cmdline`, then reapplies the original match.

## Dependencies
The implementation depends on `PlatformLinux`, `AdbClient`, `PlatformAndroidRemoteGDBServer`, generated property includes, `Module`, `Section`, `Target`, `ValueObject`, `UriParser`, LLVM `DenseMap`, and LLDB logging/status utilities.

## Integration points
It composes with `PlatformAndroidRemoteGDBServer` through `m_remote_platform_sp`, with `AdbClient` for shell and transfer fallback, with `AdbSyncService` for sync file transfer, with LLDB property settings for `package-name`, and with Linux platform methods for base process discovery and remote connection behavior.

## Risks
Shell fallbacks reject single quotes and depend on Android utilities such as `cat`, `dd`, `mktemp`, and `oatdump`. `GetSdkVersion` has minimal parse error handling. `run-as` is constructed from a property string and assumes package names are safe in single quotes. Process supplementation uses shell/xargs and may fail silently, leaving app names unresolved. `GetFile` treats sync `mode == 0` as a security/access signal and falls back, which may mask other stat anomalies.

## Test/build signals
Tests should cover URL parsing and device ID resolution, generated property registration, sync and shell fallback file download, `DownloadModuleSlice` path splitting at `!/`, SDK version caching, oat/odex symbol generation gating on SDK 23+, and process matching before and after cmdline supplementation. Build validation comes through the Android CMake target and tablegen-generated property includes.
