# Research: sources/llvm-project/lldb/source/API/SBPlatform.cpp

## Purpose
`SBPlatform.cpp` implements platform-related public APIs: remote connection options, shell command options/results, platform selection, file transfer, remote execution, launching, attaching, process enumeration, permissions, Unix signals, environment, and module-location callbacks.

## Important APIs/data structures
Private helper structs are `PlatformConnectOptions` and `PlatformShellCommand`. Public classes include `SBPlatformConnectOptions`, `SBPlatformShellCommand`, and `SBPlatform`, which wraps `PlatformSP`. Major APIs include connect/disconnect/status, OS and architecture queries, file get/put/install, shell run, launch, attach, process list, kill, directory/permission operations, signal/environment access, and `SetLocateModuleCallback`.

## Control flow
Option wrappers own heap-allocated helper structs and copy values on assignment. `SBPlatform` creates platforms by name or returns the host platform. `ExecuteConnected` centralizes invalid/not-connected checks for operations requiring an active connection. File transfer validates source existence and permissions. `Run` fills a missing working directory from platform state and delegates to `RunShellCommand`. `Launch` copies `SBLaunchInfo`, delegates, then writes updated launch info back. The locate-module callback converts internal `ModuleSpec`/`FileSpec` values to SB wrappers and copies successful results back.

## Dependencies
Dependencies include `Platform`, `Target`, `ProcessLaunchInfo`, `ProcessAttachInfo`, `ArchSpec`, `Args`, `FileSystem`, `SBLaunchInfo`, `SBModuleSpec`, `SBProcessInfoList`, `SBUnixSignals`, `SBEnvironment`, and status/error wrappers.

## Integration points
`SBPlatform` is the API entry point for remote platform control and host-platform queries. It feeds process launch/attach flows, module resolution, file synchronization, and remote shell integration.

## Risks
Several APIs require a connected platform and otherwise return explicit errors. `ConnectRemote` only uses the URL despite rsync options living in connect options, so those options must be consumed elsewhere or are inert here. `SetSDKRoot` constructs `StringRef(sysroot)` without a null check. Callback correctness depends on users filling output `SBFileSpec` values only when returning success.

## Test/build signals
Tests should cover invalid platform errors, connected versus disconnected operations, file transfer validation, shell command timeout/output/status, launch info writeback, attach errors, process enumeration, permissions, and locate-module callback conversion. Build signals include `Platform` method signature changes and callback type changes.
