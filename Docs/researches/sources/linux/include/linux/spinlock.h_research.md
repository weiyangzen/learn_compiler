# Research: sources/linux/include/linux/spinlock.h

## Purpose
This is the central generic spinlock header. It assembles architecture lock primitives, raw and regular spinlock types, SMP/UP API implementations, PREEMPT_RT substitutions, rwlock inclusion, memory-ordering helpers, reference-count locking helpers, bucket-lock allocation, and cleanup-based guard macros.

## Important APIs/Data Structures
Key public APIs include `raw_spin_lock*()`, `raw_spin_unlock*()`, `spin_lock*()`, `spin_unlock*()`, `spin_trylock*()`, `spin_is_locked()`, `spin_needbreak()`, `atomic_dec_and_lock()`, `alloc_bucket_spinlocks()`, and the `DEFINE_LOCK_GUARD_1()` guard families for spinlocks and rwlocks. The primary data structures are `raw_spinlock_t`, `spinlock_t`, and `rwlock_t`, with `spinlock_check()` mapping regular spinlocks to their raw backing lock on non-RT kernels.

## Control Flow
The header first selects architecture or UP primitives, then wires raw lock initialization/debug hooks, then includes either SMP or UP raw API bodies. For non-RT builds, regular `spin_lock()` calls delegate directly to raw spinlock operations. For `CONFIG_PREEMPT_RT`, the file switches to `spinlock_rt.h`, where regular spinlocks become RT locks while raw spinlocks remain raw. IRQ, IRQ-save, BH, nested-lock, and lockdep paths are selected by config macros.

## Dependencies
It depends on preemption, IRQ flags, bottom halves, lockdep, cleanup guards, memory barriers, `mmiowb`, architecture spinlock definitions, raw spinlock types, rwlock definitions for non-RT, and atomic APIs.

## Integration Points
This header is included by most kernel synchronization users and by subsystems that need lock guards, IRQ-safe critical sections, or atomic-refcount-to-lock transitions. It is also the integration point between architecture lock code, lockdep/debug spinlocks, PREEMPT_RT semantics, and MMIO write-barrier tracking.

## Risks
The main risks are using sleeping operations under raw/regular spinlocks, mixing raw and RT spinlocks incorrectly, assuming `spin_is_locked()` gives synchronization, mismatching IRQ-save flags, and missing the stronger ordering requirement represented by `smp_mb__after_spinlock()`.

## Test/Build Signals
Important build signals are `CONFIG_SMP`, UP, `CONFIG_DEBUG_SPINLOCK`, `CONFIG_DEBUG_LOCK_ALLOC`, and `CONFIG_PREEMPT_RT` combinations. Runtime signals include lockdep reports, preemption/IRQ imbalance warnings, atomic-dec-and-lock behavior, and stress tests that cover contention, IRQ-save, BH, nested, and guard-based paths.
