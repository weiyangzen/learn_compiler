# Research: sources/linux/kernel/entry/common.c

## Purpose
`common.c` implements generic IRQ, NMI, and return-to-user entry handling. It centralizes pending user-mode work processing, conditional preemption on IRQ exit, and lockdep/RCU/tracing transitions for interrupt and NMI entry paths.

## Important APIs/Data Structures
- `arch_do_signal_or_restart()` is a weak architecture hook for signal delivery and syscall restart handling.
- `exit_to_user_mode_loop()` drains `EXIT_TO_USER_MODE_WORK` before returning to userspace.
- `irqentry_enter()` selects user-mode versus kernel-mode IRQ entry handling.
- `raw_irqentry_exit_cond_resched()` conditionally schedules on IRQ exit.
- `irqentry_exit()` routes exit to user-mode or kernel-mode helpers.
- `irqentry_nmi_enter()` and `irqentry_nmi_exit()` perform NMI state transitions.
- `irqentry_state_t` carries state such as `exit_rcu` and prior lockdep hardirq state.

## Control Flow
On return to userspace, the loop enables interrupts, services reschedule, uprobe, livepatch, signal, notify-resume, and architecture-specific work, disables interrupts again, prepares nohz user entry, and rereads thread flags until no loop work remains. Rseq can request a restart of the exit loop. IRQ entry checks `user_mode(regs)` and invokes the matching low-level entry helper. IRQ exit either returns to user mode or kernel mode; kernel-mode exit may conditionally preempt if preemption count permits and rescheduling is needed. NMI entry and exit bracket context tracking, lockdep, hardirq tracing, ftrace, and KMSAN register unpoisoning with instrumentation-safe regions.

## Dependencies
- Entry headers such as `linux/irq-entry-common.h` and `linux/resume_user_mode.h`.
- Scheduler, tick/nohz, rseq, uprobe, livepatch, signal, lockdep, RCU, ftrace, and KMSAN helpers.
- Architecture hooks: `arch_exit_to_user_mode_work()`, `arch_irqentry_exit_need_resched()`, and signal/restart handling.
- Preemption dynamic support through static calls or static keys when configured.

## Integration Points
- Used by architectures opting into generic IRQ entry handling.
- Provides common return-to-user semantics for syscall, interrupt, and exception paths.
- Integrates livepatch, uprobes, signal delivery, restartable sequences, and deferred user-mode work into one exit loop.
- Coordinates with noinstr validation and the entry Makefile's instrumentation restrictions.

## Risks
- Interrupt state transitions are delicate; pending work is processed with interrupts enabled, then flags are reread with interrupts disabled to avoid races.
- Rseq slice extension changes scheduling behavior and has special PREEMPT_RT constraints.
- NMI paths must keep instrumentation strictly bracketed to avoid unsafe tracing or sanitizer recursion.
- Architecture hooks must preserve expectations about thread flags, register state, and context tracking.

## Test/Build Signals
- Built when `CONFIG_GENERIC_IRQ_ENTRY` selects `common.o`.
- Objtool/noinstr checks are important build-time validation.
- Runtime coverage should include signal delivery on return to user mode, reschedule-on-exit, uprobes, livepatch pending state, NMI entry/exit, and PREEMPT_DYNAMIC variants.
