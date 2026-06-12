# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeThreadLinux.cpp

## Purpose
This file implements LLDB's Linux native thread object. It owns the per-thread register context, tracks stop state and stop descriptions, installs hardware watchpoints/breakpoints, resumes or single-steps with ptrace, and requests asynchronous stops.

## Important APIs/data structures
Key methods include the constructor, `GetName`, `GetState`, `GetStopReason`, watchpoint/breakpoint set/remove, `Resume`, `SingleStep`, all `SetStoppedBy*` helpers, `RequestStop`, `MaybeLogStateChange`, `GetProcess`, and `GetSiginfo`. Important data structures are `ThreadStopInfo`, `NativeRegisterContextLinux`, watchpoint index maps, `SingleStepWorkaround`, and optional `siginfo_t`/memory-tag data used in stop descriptions.

## Control flow
Construction creates an architecture-specific register context from the owning process architecture and initializes state as stopped. Resume clears stop info, invalidates registers, re-applies process-level hardware watchpoint/breakpoint maps to this thread, applies any single-step workaround, and calls `PTRACE_CONT`. Single-step similarly clears state and uses hardware single stepping when available, otherwise `PTRACE_CONT` plus workaround behavior. Stop helper methods update `m_state`, `m_stop_info`, and descriptions for signals, breakpoints, watchpoints, forks, exec, trace, processor trace, and exit.

## Dependencies
Dependencies include `NativeProcessLinux`, `NativeRegisterContextLinux`, `SingleStepCheck`, `HostNativeThread`, Linux ptrace/support helpers, `CrashReason`, `MemoryTagManagerAArch64MTE`, LLDB logging/state utilities, and `tgkill` via `syscall`.

## Integration points
`NativeProcessLinux` is a friend and drives private resume/stop transitions. The register context supplies watchpoint/breakpoint primitives and register invalidation. MTE synchronous tag-check faults are annotated by asking the process to read memory tags.

## Risks
Thread state must remain synchronized with ptrace operations and process-level maps. Hardware watchpoints/breakpoints are per-thread on Linux, so resume reapplication is essential. Stop descriptions can depend on best-effort reads, especially MTE tag annotation. `RequestStop` uses `tgkill`, so pid/tid correctness matters.

## Test/build signals
Linux native process tests should cover stop reasons, signal delivery, stepping, breakpoint/watchpoint propagation across threads, fork/vfork/exec stops, processor trace stops, `GetSiginfo`, and AArch64 MTE fault annotation.
