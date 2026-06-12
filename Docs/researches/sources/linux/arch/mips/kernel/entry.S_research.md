# Research: sources/linux/arch/mips/kernel/entry.S

## Purpose
Implements core return-from-exception and return-from-syscall assembly on MIPS, including work-pending checks, signal/reschedule handling, partial vs full register restore, and the instruction hazard barrier helper.

## Important APIs/Data Structures
Important entry points are `ret_from_exception`, `ret_from_irq`, `__ret_from_irq`, `ret_from_kernel_thread`, `ret_from_fork`, `syscall_exit`, `syscall_exit_partial`, `restore_all`, `restore_partial`, and `mips_ihb`.

## Control Flow
The code distinguishes returns to kernel vs user mode, checks thread flags for reschedule or signal work, invokes `schedule`, `do_notify_resume`, or `syscall_trace_leave` as needed, then restores either the full or partial register frame before returning with interrupts in the correct state.

## Dependencies
Depends on asm-offset constants, stackframe macros, thread-info layout, optional preemption, trace-irqflags, rseq debug hooks, and C helpers such as `schedule`, `do_notify_resume`, and `preempt_schedule_irq`.

## Integration Points
This is one of the central architecture entry/exit paths and is tightly integrated with exception handling, syscall tracing, signal delivery, preemption, and low-level IRQ state tracking.

## Risks
Return paths are unforgiving. A wrong flag test, restore order, or interrupt-state transition here can break every syscall and interrupt exit path on the architecture.

## Test/Build Signals
Build signal is successful assembly against generated offsets and macros. Runtime confidence comes from the stability of all exception, interrupt, and syscall return paths across the system.
