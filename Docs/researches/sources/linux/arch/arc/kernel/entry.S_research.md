# Research: sources/linux/arch/arc/kernel/entry.S

## Purpose
Provides ISA-shared ARC syscall, trap, and return-to-user logic that is textually included by the ISA-specific entry files.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
It wraps clone syscalls, handles `ret_from_fork`, dispatches instruction and machine-check faults, implements syscall tracing around `sys_call_table`, handles non-syscall traps, and finishes with the user-versus-kernel return slow paths for reschedule, signal, and notify-resume work.

## Dependencies
- Has few explicit includes; dependencies are mostly compile-time conventions and neighboring ARC architecture files.

## Integration Points
Included by both `entry-arcv2.S` and `entry-compact.S`, and relies on many C helpers such as `syscall_trace_enter`, `do_signal`, `do_notify_resume`, and `preempt_schedule_irq`.

## Risks
This code glues Linux work-flag semantics onto ARC trap state. If register saves, syscall argument assumptions, or slow-path loops drift, debugging and signal delivery break badly.

## Test/Build Signals
Covered by every syscall and most return-to-user transitions on ARC.
