# Research: sources/llvm-project/lldb/source/Host/posix/HostProcessPosix.cpp

## Purpose
Implements POSIX process-handle operations for LLDB's `HostProcess` abstraction: signaling, termination, process-id retrieval, running checks, and child monitoring delegation.

## Important APIs/Data Structures
The class wraps a POSIX process id in `HostNativeProcessBase`. Key methods are the constructors, `Signal`, static `Signal(process, signo)`, `Terminate`, `GetProcessId`, `IsRunning`, and `StartMonitoring`.

## Control Flow
The default invalid process sentinel is `0`. Instance `Signal` rejects invalid handles, then calls static `Signal`, which invokes `kill(process, signo)` and translates errno to `Status`. `Terminate` sends `SIGKILL`. `IsRunning` sends signal `0`, relying on POSIX existence/permission semantics. `StartMonitoring` delegates to `Host::StartMonitoringChildProcess`.

## Dependencies
Depends on `Host`, `HostProcessPosix`, `Status`, POSIX `kill`, `SIGKILL`, and `unistd`/signal headers.

## Integration Points
Used by POSIX process launchers and platform code that need a lightweight host process token. Monitoring connects the process wrapper to LLDB's host child-process callback machinery.

## Risks
`kill(pid, 0)` can fail for permission reasons even if a process exists, so `IsRunning` reflects LLDB's ability to signal rather than pure liveness. The invalid sentinel `0` avoids accidental process-group signaling. Termination is unconditional `SIGKILL`, leaving graceful shutdown to higher layers.

## Test/Build Signals
Tests should cover invalid process errors, signaling a live child, `IsRunning` before and after process exit, and monitor callback dispatch. Build signals are straightforward POSIX signal API availability.
