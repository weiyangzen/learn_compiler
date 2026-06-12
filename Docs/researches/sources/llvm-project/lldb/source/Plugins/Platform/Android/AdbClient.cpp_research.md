# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/AdbClient.cpp

## Purpose
This file implements LLDB's low-level Android Debug Bridge client and sync service. It handles ADB server connection setup, device selection, shell execution, port forwarding, file pull/push/stat through the ADB sync protocol, and device ID resolution.

## Important APIs/data structures
The implementation backs `AdbClient` and `AdbSyncService`. Important helpers include `ReadAllBytes`, `ReadAdbMessage`, `ReadResponseStatus`, `SendAdbMessage`, `ConnectToAdb`, `EnterSyncMode`, and `SelectTargetDevice`. Protocol constants include `OKAY`, `FAIL`, `DATA`, `DONE`, `SEND`, `RECV`, `STAT`, sync packet length `8`, max push chunk size `2 KiB`, and default remote file mode `0100770`. `DataEncoder` and `DataExtractor` encode/decode little-endian sync packets.

## Control flow
`AdbClient` creates a `ConnectionFileDescriptor` and connects to `127.0.0.1:5037`, or `ANDROID_ADB_SERVER_PORT`. Device IDs are resolved from an explicit ID, `ANDROID_SERIAL`, or `host:devices` if exactly one device is connected. Port forwarding sends `host-serial:<device>:forward...` or `killforward...` and expects `OKAY`. Shell execution selects the target device, sends `shell:<command>`, reads until connection completion or timeout, and treats `/system/bin/sh:` output as likely command failure. `AdbSyncService::SetupSyncConnection` connects, selects the device, and enters `sync:` mode. Pull sends `RECV` and consumes `DATA` chunks until `DONE`; push sends `SEND`, repeated `DATA`, then `DONE`; stat sends `STAT` and parses mode, size, and mtime.

## Dependencies
The file depends on LLDB connection abstractions, `ConnectionFileDescriptor`, `FileSystem`, `FileSpec`, `Status`, logging, `DataEncoder`, `DataExtractor`, LLVM file utilities, C++ streams, and environment variables.

## Integration points
`PlatformAndroid` uses `AdbClient` for shell commands, downloads by `cat` or `dd`, SDK version lookup, and process cmdline supplementation. `PlatformAndroidRemoteGDBServer` uses it for platform and gdbserver port forwarding. `AdbSyncService` supplies Android file transfer for `GetFile` and `PutFile`.

## Risks
ADB protocol handling assumes complete length-prefixed messages and fixed little-endian sync headers. `ResolveDeviceID` errors when zero or multiple devices are connected without an explicit serial. Shell command failures are inferred from output, since ADB shell status is not propagated here. Single quotes in higher-level file paths are rejected by callers because shell fallback quoting is simple. Timeouts and connection status can produce partial output or ambiguous failures.

## Test/build signals
Useful tests include mocked ADB responses for `OKAY`/`FAIL`, device ID resolution with explicit, environment, single-device, and ambiguous cases, shell timeout behavior, port forward creation/deletion, pull/push/stat sync packet handling, and local output-file write failures. Build signals are the Android plugin target linking Support and LLDB Host/Utility connection code.
