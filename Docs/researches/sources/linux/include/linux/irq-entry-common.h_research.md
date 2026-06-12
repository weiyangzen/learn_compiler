# Research: sources/linux/include/linux/irq-entry-common.h

## Purpose
This header declares common architecture-independent entry/exit helpers for interrupts, exceptions, NMIs, and transitions back to user mode. It coordinates tracing, RCU, lockdep, preemption, signal work, and syscall/user-return work around low-level entry paths.

## Important APIs and Data Structures
Important definitions include `EXIT_TO_USER_MODE_WORK`, `irqentry_state_t`, `arch_exit_to_user_mode_work()`, `arch_exit_to_user_mode_prepare()`, `arch_do_signal_or_restart()`, `exit_to_user_mode_loop()`, `irqentry_exit_cond_resched()`, `irqentry_exit()`, and `irqentry_nmi_exit()`. Conditional static-call/static-key forms support dynamic preemption behavior.

## Control Flow
Entry code records an `irqentry_state_t`, marks transitions into kernel/IRQ/NMI context, and on exit decides whether to return to kernel mode or user mode. User-mode exit loops process pending thread work such as rescheduling, signals, notifications, and task work before returning.

## Dependencies
The header depends on architecture `pt_regs`, tracing, context tracking, RCU, preempt models, static calls/keys, and thread-info work flags.

## Integration Points
It is included by architecture entry code that wants the generic IRQ entry model while retaining hooks for architecture-specific preparation and signal restart behavior.

## Risks
This code is `noinstr`-sensitive and runs at fragile entry/exit boundaries. Incorrect instrumentation, context tracking, or preemption decisions can break lockdep, RCU quiescence, or user-return correctness.

## Test/Build Signals
Build signals include architecture entry builds across preemption models. Runtime signals include lockdep/RCU splat absence, interrupt/NMI tracing correctness, signal delivery after interrupts, and scheduling behavior on return to user mode.
