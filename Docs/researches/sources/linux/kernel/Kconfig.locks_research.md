# Research: sources/linux/kernel/Kconfig.locks

## Purpose

`Kconfig.locks` defines architecture and generic lock implementation symbols controlling whether spinlock/rwlock operations are inlined, whether owner spinning is enabled for mutexes/rwsems, and whether queued spinlocks/rwlocks and MMIO write barriers are used.

## Important APIs and Data Structures

- `ARCH_INLINE_*` symbols describe architecture support for inlining spin, read, and write lock operations.
- `INLINE_*` symbols become enabled under `!DEBUG_SPINLOCK` and matching architecture/generic lockbreak/preemption constraints.
- `UNINLINE_SPIN_UNLOCK` can force out-of-line spin unlock paths.
- `ARCH_SUPPORTS_ATOMIC_RMW`, `MUTEX_SPIN_ON_OWNER`, `RWSEM_SPIN_ON_OWNER`, and `LOCK_SPIN_ON_OWNER` control optimistic owner spinning.
- `ARCH_USE_QUEUED_SPINLOCKS`, `QUEUED_SPINLOCKS`, `ARCH_USE_QUEUED_RWLOCKS`, and `QUEUED_RWLOCKS` select queued lock implementations.
- `ARCH_HAS_MMIOWB` and `MMIOWB` enable architecture memory-mapped I/O write barrier support.

## Control Flow

There is no runtime code here. Kconfig computes lock implementation symbols from architecture capabilities, debug settings, SMP, preemption mode, and RT constraints. Those symbols determine which inline functions and object files are compiled in locking headers and kernel locking code.

## Dependencies

The symbols depend on `DEBUG_SPINLOCK`, `GENERIC_LOCKBREAK`, `PREEMPTION`, `SMP`, `PREEMPT_RT`, and architecture-declared capabilities.

## Integration Points

Locking headers and kernel locking implementation use these symbols to choose inline versus out-of-line code paths. Scheduler and synchronization code benefit from owner spinning when enabled. Queued locks integrate with SMP scalability paths. `MMIOWB` is used by drivers and architecture code that need ordered MMIO writes around locks.

## Risks

Incorrect architecture declarations can produce invalid locking code or break debug/RT semantics. Inlining decisions interact with preemption and debug spinlock instrumentation, so enabling a fast path under the wrong condition can hide diagnostics or create latency issues. Queued rwlocks are disabled on `PREEMPT_RT`, reflecting different real-time locking requirements.

## Test and Build Signals

Build signals include generated `CONFIG_INLINE_*`, queued lock, and owner-spinning symbols. Runtime signals include lockdep cleanliness, spinlock debug compatibility, RT build compatibility, and scalability/latency behavior on SMP systems.
