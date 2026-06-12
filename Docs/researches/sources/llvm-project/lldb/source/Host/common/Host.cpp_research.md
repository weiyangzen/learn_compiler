# Research: sources/llvm-project/lldb/source/Host/common/Host.cpp

## Purpose
`Host.cpp` implements common host services for LLDB: system logging setup, environment access, child-process monitoring, signal name mapping, shell command execution, process launching delegation, process termination, connection creation, wait-status formatting, and process discovery dispatch.

## Important APIs and Data Structures
Key APIs are `Host::GetEnvironment`, `StartMonitoringChildProcess`, `RunShellCommand`, `LaunchProcess`, `Kill`, `CreateDefaultConnection`, `FindProcesses`, and `WaitStatus::Decode`. `ShellInfo` stores monitored shell process results and uses `Predicate<bool>` to notify the waiting caller. `SystemLogHandler` bridges log messages to `Host::SystemLog`.

## Control Flow
On non-Apple/non-Windows systems, process monitoring launches a thread that waits on `waitpid`, handles cancellation through SIGUSR1 on Linux or pthread cancellation elsewhere, decodes exit or signal status, and invokes the callback with cancellation disabled around callback execution. `RunShellCommand` builds a `ProcessLaunchInfo`, optionally converts arguments for a shell, creates temporary output/error files, redirects standard descriptors with file actions, launches the process, waits for the monitor callback or timeout, kills timed-out commands, reads captured output through `FileSystem`, and removes temporary files. `LaunchProcess` selects a platform launcher and wraps it in `MonitoringProcessLauncher`.

## Dependencies
This file depends on host process, thread, launch, file action, file system, logging, connection, and predicate abstractions. It uses POSIX process APIs on Unix-like systems, Windows-specific connection/launcher classes under `_WIN32`, and Mach/Darwin declarations where applicable.

## Integration Points
Many LLDB subsystems use `Host` as the platform service entry point. Shell commands power expression or command helpers, process launchers use `ProcessLaunchInfo`, and connection creation feeds debugger transport code. `WaitStatus` formatting integrates with LLDB logging and diagnostics.

## Risks
`RunShellCommand` relies on temp files for output capture and must clean them in all paths. Timeout handling kills the process and waits briefly for monitor notification, which can still race with process cleanup. Monitoring cancellation is platform-specific and signal-based on Linux. Some methods are stubs outside Darwin/Windows, including system log, bundle resolution, external editor opening, and interactive graphic session detection.

## Test/Build Signals
Tests should cover shell command success, exit status, signal status, stdout/stderr capture, timeouts, temp-file cleanup, process monitoring callbacks, and wait-status formatting. Build signals include `_WIN32`, `__APPLE__`, Linux cancellation behavior, and availability of POSIX process headers.
