# Research: sources/llvm-project/lldb/source/Host/common/MonitoringProcessLauncher.cpp

## Purpose
`MonitoringProcessLauncher.cpp` decorates a concrete `ProcessLauncher` with executable resolution and post-launch process monitoring. It ensures launched processes have valid executable paths and active monitor callbacks.

## Important APIs and Data Structures
The main type is `MonitoringProcessLauncher`, which owns `m_delegate_launcher`. Its key API is `LaunchProcess(const ProcessLaunchInfo&, Status&)`.

## Control Flow
`LaunchProcess` copies the incoming launch info, clears the error, and checks the executable path. If it does not exist, it resolves the path normally and then through PATH lookup. If still missing, it returns an invalid `HostProcess` with an error. It updates the resolved executable, asserts the launch is not in a TTY, delegates actual launch, and if a valid pid is returned, starts process monitoring using the original launch info's callback. Monitoring thread launch failure is converted into an error.

## Dependencies
This file depends on `MonitoringProcessLauncher`, `FileSystem`, `HostProcess`, `ProcessLaunchInfo`, LLDB logging, and LLVM filesystem support.

## Integration Points
`Host::LaunchProcess` wraps platform-specific launchers in this class. The wrapper bridges process launch with `HostProcess::StartMonitoring`, so command execution and debugger launch flows can receive exit notifications.

## Risks
The function asserts that a monitor callback exists when a process id is valid. Callers that launch without a callback violate this assumption. The TTY launch flag is asserted away here, so TTY launching must be handled by another path. It records monitor-thread startup failure after the process has already launched, leaving the caller with a live process and an error.

## Test/Build Signals
Tests should cover executable path resolution, PATH lookup, missing executable diagnostics, delegate launch failure, valid pid without callback assertions in debug builds, monitor thread failure, and successful monitor startup logging.
