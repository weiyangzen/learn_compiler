# Research: sources/linux/include/linux/local_lock_internal.h

## Purpose
Implements the configuration-specific local lock internals used by `local_lock.h`. It maps local locks to preemption/IRQ control on non-RT kernels and per-CPU spinlocks on PREEMPT_RT.

## Important APIs/Data Structures
On non-RT, `local_lock_t` and `local_trylock_t` are context lock structures with optional lockdep map/owner data; `local_trylock_t` also tracks `acquired`. On PREEMPT_RT, both map to `spinlock_t`. Key internals include `INIT_LOCAL_LOCK`, `INIT_LOCAL_TRYLOCK`, `__local_lock*`, `__local_unlock*`, `__local_trylock*`, nested-BH helpers, and `__this_cpu_local_lock`.

## Control Flow
Non-RT locking disables preemption or interrupts and records lockdep ownership. Unlocking releases lockdep state and re-enables the prior context. PREEMPT_RT disables migration and uses a spinlock so critical sections remain preemptible; IRQ variants collapse to the same lock behavior with flags normalized.

## Dependencies
Requires percpu definitions, IRQ flags, lockdep, debug locks, current task access, and on PREEMPT_RT also scheduler and spinlock headers.

## Integration Points
This file is included only through `local_lock.h`. It integrates with lockdep wait types, context analysis attributes, and PREEMPT_RT spinlock semantics.

## Risks
Direct inclusion is rejected by a preprocessor error. Non-RT `__local_lock_is_locked` assumes preemption or migration is already disabled. PREEMPT_RT trylocks are unsafe in NMI/hardirq and deliberately fail there.

## Test/Build Signals
Important build configurations are `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_LOCK_ALLOC`, `WARN_CONTEXT_ANALYSIS`, and lockdep. Runtime diagnostics come from lockdep owner checks, IRQ/preemption assertions, and RT-specific context constraints.
