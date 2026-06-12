# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeProcessAIX.cpp

## Purpose
Implements LLDB's native AIX process protocol using `ptrace`, fork/exec launch helpers, SIGCHLD collection, memory access, software breakpoints, and minimal process lifecycle control.

## Important APIs/data structures
`NativeProcessAIX::Manager`, `Launch`, `Attach`, `WaitPid`, `SigchldHandler`, `Resume`, `Kill`, `ReadMemory`, `WriteMemory`, `SetBreakpoint`, `RemoveBreakpoint`, `PtraceWrapper`, `GetSPRs`, and `SetSPRs`.

## Control flow
Launch creates traced inferior startup state, constructs `NativeProcessAIX`, and seeds initial threads. Attach calls AIX ptrace attach for a PID and returns attached thread IDs. SIGCHLD handling drains wait statuses and dispatches them to tracked processes. Resume delegates to resume actions; memory and register helpers route through `ptrace`. Kill sends termination and removes process tracking.

## Dependencies
Depends on AIX ptrace requests, `waitpid`, LLDB `NativeProcessProtocol`, `ProcessLaunchInfo`, `NativeThreadAIX`, software-breakpoint helpers, POSIX file descriptor flags, and host process-launch support.

## Integration points
Provides the native process backend used by lldb-server on AIX and by AIX register/thread contexts. Register contexts call `PtraceWrapper`, while thread management exposes state to the generic native debugging protocol.

## Risks
Several operations are explicitly unsupported or skeletal, including halt, detach, signal, interrupt, module load-address queries, and thread refresh. Wait-status handling is still limited, and ptrace word-size/alignment behavior is platform-sensitive.

## Test/build signals
Build on AIX is the first signal. Runtime signals include successful lldb-server launch/attach, ptrace memory reads/writes, software breakpoint installation, and predictable errors for unsupported operations.
