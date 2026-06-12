# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD/NativeThreadFreeBSD.cpp

## Purpose
Implements the FreeBSD native thread object used by LLDB's native process plugin. It controls thread resume/suspend/step, records stop reasons, exposes register context access, and manages hardware watchpoint and breakpoint indices.

## Important APIs/data structures
The constructor creates a host native FreeBSD register context. Public protocol methods include `GetName`, `GetState`, `GetStopReason`, `GetRegisterContext`, watchpoint and hardware breakpoint operations, and `GetSiginfo`. Stop state is stored in `m_state`, `m_stop_info`, and `m_stop_description`, while maps track address-to-debug-register-index ownership for watchpoints and hardware breakpoints.

## Control flow
`Resume`, `SingleStep`, and `Suspend` issue FreeBSD ptrace commands and update thread state. Stop helper methods normalize event-specific data into `ThreadStopInfo`; watchpoint stops also encode address, index, and hit address in the description string. `GetName` queries `sysctl` for process threads and returns the matching `ki_tdname`. `GetStopReason` returns data only for stopped-like states and logs rejection for running or transitional states.

## Dependencies
The file depends on `NativeProcessFreeBSD::PtraceWrapper`, FreeBSD ptrace requests such as `PT_RESUME`, `PT_CLEARSTEP`, `PT_SETSTEP`, `PT_SUSPEND`, and `PT_LWPINFO`, plus `sysctl` process-thread metadata. Crash descriptions use POSIX crash reason helpers.

## Integration points
`NativeProcessFreeBSD` is a friend and drives the private state-transition methods when wait events arrive. Register operations delegate to the architecture-specific `NativeRegisterContextFreeBSD` instance. `CopyWatchpointsFrom` transfers debug-register state when thread state must be cloned.

## Risks
The state model assumes ptrace operations and LLDB's cached state stay synchronized. Single-step clearing treats `EINVAL` as benign for unsupported hardware stepping, but other errors abort resume. `GetSiginfo` only succeeds for signal events that include `PL_FLAG_SI`.

## Test/build signals
Runtime coverage should exercise resume, step, suspend, signal stops, breakpoint stops, watchpoint stops, fork/vfork events, thread naming, and siginfo reads. Hardware watchpoint tests should verify the address-index maps remain consistent after failed and successful clear operations.
