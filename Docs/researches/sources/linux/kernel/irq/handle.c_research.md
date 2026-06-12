# Research: sources/linux/kernel/irq/handle.c

## Purpose
Contains core interrupt event dispatch: bad IRQ handling, threaded handler wakeup, per-action handler invocation, interrupt accounting/randomness hooks, optional long-handler warnings, and generic architecture IRQ entry glue.

## Important APIs/data structures
Public APIs include `handle_bad_irq()`, `no_action()`, `__irq_wake_thread()`, `__handle_irq_event_percpu()`, `handle_irq_event_percpu()`, `handle_irq_event()`, `set_handle_irq()`, and `generic_handle_arch_irq()`. It uses `struct irq_desc`, `struct irqaction`, thread flags such as `IRQTF_RUNTHREAD`, and descriptor fields `threads_oneshot` and `threads_active`.

## Control flow
Flow handlers call `handle_irq_event()`, which clears pending state, marks `IRQD_IRQ_INPROGRESS`, drops the descriptor lock, runs each action handler, then reacquires the lock and clears in-progress state. A handler returning `IRQ_WAKE_THREAD` triggers `__irq_wake_thread()` when a thread function exists; this sets run flags, tracks oneshot state, increments active thread count, and wakes the thread. Optional boot parameter `irqhandler.duration_warn_us=` enables per-handler duration warnings.

## Dependencies
Depends on tracepoints, scheduler wakeups, IRQ thread infrastructure, descriptor internals, random interrupt entropy, spurious interrupt accounting, and optional `CONFIG_GENERIC_IRQ_MULTI_HANDLER`.

## Integration points
Called by flow handlers in `chip.c` and descriptor handling in `irqdesc.c`. Architecture code installs the root handler through `set_handle_irq()` when multi-handler support is enabled.

## Risks
Hard IRQ handlers must keep interrupts disabled; the code warns and disables them again if a handler returns with IRQs enabled. Thread wake logic depends on precise synchronization with oneshot finalization and `synchronize_irq()`. Long-handler warnings rely on local clock and static key setup.

## Test/build signals
Core object is always built. Signals include correct handler return aggregation, trace entry/exit events, thread wakeups for `IRQ_WAKE_THREAD`, spurious accounting through `note_interrupt()`, and boot-parameter-controlled duration warnings.
