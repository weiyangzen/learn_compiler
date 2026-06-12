# Research: sources/linux/include/linux/preempt.h

## Purpose
Defines preemption count layout, interrupt-context predicates, preempt enable/disable macros, need-resched folding, preempt notifiers, nested preempt helpers, and preemption model queries.

## Important APIs/data structures
Bit fields divide `preempt_count()` into preempt, softirq, hardirq, and NMI regions with masks and offsets. Context helpers include `nmi_count()`, `hardirq_count()`, `softirq_count()`, `irq_count()`, `in_nmi()`, `in_hardirq()`, `in_softirq()`, `in_interrupt()`, and `in_atomic()`. Control macros include `preempt_disable()`, `preempt_enable()`, no-resched/notrace variants, `preempt_check_resched()`, `preempt_set_need_resched()`, and `preempt_fold_need_resched()`. `struct preempt_ops` and `struct preempt_notifier` support scheduler callbacks. Model helpers report none, voluntary, full, lazy, RT, and preemptible behavior.

## Control flow
Kernel code increments preempt count on critical entry, decrements on exit, and checks rescheduling when becoming preemptible. IRQ/NMI/softirq nesting is encoded in the same count. Optional preempt notifiers run on task switch events.

## Dependencies
Deeply tied to `preempt_count()`, scheduler internals, IRQ flags, trace/debug preempt configs, module builds, `CONFIG_PREEMPT_COUNT`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_RT`, `CONFIG_PREEMPT_NOTIFIERS`, and `CONFIG_PREEMPT_DYNAMIC`.

## Integration points
Used across locking, scheduler, interrupt handling, RCU-sensitive code, tracing, KVM-like preempt notifiers, and dynamic preemption model reporting.

## Risks
Mismatched preempt disable/enable corrupts scheduling behavior and can deadlock or introduce sleeps in atomic context. RT alters softirq/hardirq and lock offsets, so assumptions from non-RT builds may be wrong. Module-specific preempt count behavior differs.

## Test/build signals
Build matrix should include preempt count off/on, preemption off/on, RT, debug preempt, preempt notifiers, and dynamic preemption. Runtime signals include lockdep/DEBUG_PREEMPT warnings, correct `in_atomic()` behavior, notifier callbacks, and reschedule points after enabling preemption.
