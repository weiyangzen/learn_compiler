# Research: sources/linux/include/linux/rseq_entry.h

## Purpose
This header contains inline and slow-path entry/exit helpers for restartable sequences. It performs user-space rseq ID updates, critical-section abort fixups, trace/stat hooks, IRQ-entry marking, and optional time-slice extension handling.

## Important APIs/Data Structures
It defines `struct rseq_stats` under `CONFIG_RSEQ_STATS`, trace helpers `rseq_trace_update()` and `rseq_trace_ip_fixup()`, and key entry hooks such as `rseq_note_user_irq_entry()`, `rseq_exit_to_user_mode_restart()`, `rseq_syscall_exit_to_user_mode()`, `rseq_irqentry_exit_to_user_mode()`, `rseq_debug_syscall_return()`, and `rseq_grant_slice_extension()`. Internal helpers include `rseq_update_user_cs()`, `rseq_set_ids_get_csaddr()`, and `rseq_update_usr()`.

## Control Flow
On user IRQ entry, the task event state records `user_irq`. On exit to user mode, `rseq_exit_to_user_mode_restart()` checks the TIF work state, updates CPU/MM/node IDs when they changed, optionally reads `rseq_cs`, and fixes the instruction pointer to the abort IP if execution was inside a critical section. Faults or invalid debug-state conditions bounce to the notify-resume slow path. Slice-extension code can grant a short continuation by updating user control state and deferring reschedule with a timer.

## Dependencies
The header depends on `CONFIG_RSEQ`, generic entry support, uaccess helpers, scheduler signal state, hrtimer rearm support, static keys, tracepoint definitions, and `linux/rseq.h`. Many paths are compiled out to stubs when configs are disabled.

## Integration Points
Architecture entry code includes this header to inline fast paths into return-to-user handling. It integrates with tracepoints, lockdep, pagefault disabling, TIF flags, scheduler reschedule bits, and user ABI fields in `struct rseq`.

## Risks
This code directly reads and writes user memory while controlling instruction-pointer fixup; invalid address checks, signature validation, and pagefault handling are critical. The fast path intentionally performs fewer checks than debug mode. Slice extension modifies reschedule state and uses a timer safety net, so ordering around interrupts is delicate. The local source snapshot contains duplicated comment text, which is harmless semantically but useful as a source-copy quality signal.

## Test/Build Signals
Build combinations should include `CONFIG_RSEQ`, `CONFIG_GENERIC_ENTRY`, `CONFIG_TRACEPOINTS`, `CONFIG_RSEQ_STATS`, `CONFIG_DEBUG_RSEQ`, and `CONFIG_RSEQ_SLICE_EXTENSION`. Runtime tests need interrupted critical sections, invalid descriptors, signature mismatch, page-faulting rseq areas, syscall/IRQ exit, and slice grant/revoke/expiry behavior.
