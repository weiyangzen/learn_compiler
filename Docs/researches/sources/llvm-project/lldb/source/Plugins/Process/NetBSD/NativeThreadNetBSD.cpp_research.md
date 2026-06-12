# Research: sources/llvm-project/lldb/source/Plugins/Process/NetBSD/NativeThreadNetBSD.cpp

## Purpose
`NativeThreadNetBSD.cpp` implements the NetBSD native LWP thread object, including per-thread resume/step/suspend operations, stop-reason tracking, LWP name lookup, register context access, and hardware breakpoint/watchpoint bookkeeping.

## Important APIs/data structures
Key methods include `Resume`, `SingleStep`, `Suspend`, `SetStoppedBySignal`, `SetStoppedByBreakpoint`, `SetStoppedByTrace`, `SetStoppedByExec`, `SetStoppedByWatchpoint`, fork/vfork stop setters, `GetName`, `GetStopReason`, `GetRegisterContext`, watchpoint/breakpoint setters/removers, and `CopyWatchpointsFrom`. State is stored in `m_state`, `m_stop_info`, `m_reg_context_up`, `m_stop_description`, `m_watchpoint_index_map`, and `m_hw_break_index_map`.

## Control flow
Resume clears single-step after `PT_RESUME`; single-step resumes then sets step mode; suspend issues `PT_SUSPEND`. Stop setter methods normalize thread state and fill `ThreadStopInfo`. Signal stops add crash descriptions for fatal signal classes via POSIX crash-reason helpers. Name lookup uses `PT_LWPSTATUS` when available, otherwise `sysctl(KERN_LWP)`. Hardware watchpoint and breakpoint methods remove existing entries, set new debug-register slots, and remember address-to-index mappings.

## Dependencies
The file depends on `NativeProcessNetBSD`, `NativeRegisterContextNetBSD`, POSIX crash reasons/logging, LLDB state/register utilities, NetBSD ptrace and sysctl LWP APIs, and x86 debug-register support through the register context.

## Integration points
`NativeProcessNetBSD` creates and mutates these thread objects in response to ptrace events. The process resume path delegates per-LWP actions to `Resume`, `SingleStep`, or `Suspend`. Watchpoint hits are reported through stop descriptions read by the gdb-remote layer.

## Risks
Watchpoint and hardware breakpoint methods assert the thread is stopped. `SetStopped` clears the description before specialized setters refill it. Sysctl fallback name lookup can fail silently and return an empty string. Copying watchpoints assumes compatible register-context types.

## Test/build signals
Signals include per-LWP resume/step/suspend ptrace calls, signal crash descriptions, stop-reason mapping for all supported events, LWP name lookup, hardware watchpoint hit description formatting, and watchpoint copying on LWP creation.
