# Research: sources/llvm-project/lldb/source/Host/windows/HostProcessWindows.cpp

## Purpose
Implements Windows `HostProcess` handle management: termination, process-id lookup, running checks, monitoring via a helper thread, and owned-handle cleanup.

## Important APIs/Data Structures
`HostProcessWindows` wraps a process `HANDLE` in `HostNativeProcessBase` and tracks `m_owns_handle`. Important methods are constructors, destructor, `SetOwnsHandle`, `Terminate`, `GetProcessId`, `IsRunning`, `StartMonitoring`, and `Close`.

## Control Flow
`Terminate` calls `TerminateProcess`. `GetProcessId` maps invalid handles to `-1`, otherwise calls Win32 `GetProcessId`. `IsRunning` checks `GetExitCodeProcess` for `STILL_ACTIVE`. `StartMonitoring` duplicates the process handle, launches `ChildProcessMonitor`, waits for process exit, reports pid/signal/exit code through the callback, then closes the duplicate handle.

## Dependencies
Depends on `HostThread`, `ThreadLauncher`, Windows process APIs, LLVM Windows error mapping, and LLDB `Status`.

## Integration Points
Returned by `ProcessLauncherWindows` and used by process-management code that needs lifecycle operations and exit callbacks for launched inferiors.

## Risks
Ownership must be set correctly to avoid handle leaks or double closes. Monitoring uses a duplicate handle, so it survives wrapper destruction. `Terminate` always uses exit code 0, which may obscure termination cause.

## Test/Build Signals
Tests should cover launch handle ownership, terminate, running status before/after exit, monitor callback values, and duplicate-handle failures. Build signals are Win32 process and threading APIs.
