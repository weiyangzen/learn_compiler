# Research: sources/llvm-project/lldb/source/Host/common/HostProcess.cpp

## Purpose
`HostProcess.cpp` implements the lightweight public wrapper around `HostNativeProcess`. It gives common LLDB code a stable process handle object while delegating all platform-specific work to the native process implementation.

## Important APIs and Data Structures
`HostProcess` owns `m_native_process`, constructed either empty or from a raw `lldb::process_t`. APIs include `Terminate`, `GetProcessId`, `IsRunning`, `StartMonitoring`, and native process accessors.

## Control Flow
Constructors allocate a `HostNativeProcess`. Each public operation forwards directly to the native object. `StartMonitoring` passes the child-process callback through to native monitoring support and returns an `Expected<HostThread>`.

## Dependencies
The file depends on `HostProcess.h`, `HostNativeProcess.h`, and `HostThread.h`.

## Integration Points
Process launchers return `HostProcess` values. `MonitoringProcessLauncher` uses `GetProcessId` and `StartMonitoring` after a successful launch. Higher-level host APIs can call `Terminate` or inspect running state without depending on platform-specific process types.

## Risks
The wrapper does not enforce any lifecycle policy beyond forwarding. If `HostNativeProcess` is default-constructed, methods must tolerate invalid process handles. Since the native process is heap-owned, correctness depends on the platform implementation honoring the common contract.

## Test/Build Signals
Tests should cover default invalid process behavior, process-id forwarding, terminate forwarding, monitoring thread creation, and running-state checks through platform native process implementations.
