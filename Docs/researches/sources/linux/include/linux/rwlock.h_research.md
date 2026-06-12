# Research: sources/linux/include/linux/rwlock.h

## Purpose
This header provides the generic public rwlock operation macros used through `spinlock.h` on non-RT paths.

## Important APIs/Data Structures
It defines `rwlock_init()`, raw read/write lock/unlock wrappers, `read_lock*()`, `write_lock*()`, `read_trylock()`, `write_trylock()`, IRQ-save/restore variants, bottom-half variants, nested write locking, and `rwlock_is_contended()`.

## Control Flow
Public macros route to `_raw_*` functions. Debug spinlock builds use out-of-line `do_raw_*` helpers; normal builds call architecture `arch_read_lock()`, `arch_write_lock()`, and try/unlock helpers. IRQ-save variants type-check flags and preserve interrupt state according to SMP/debug configuration.

## Dependencies
This file must be included only from inside spinlock headers. It depends on `rwlock_t`, architecture rwlock operations, preemption/IRQ helpers, lockdep annotations, and debug spinlock config.

## Integration Points
Kernel code uses these APIs for short non-sleeping reader/writer critical sections. `rwlock_api_smp.h` supplies SMP/debug implementations for `_raw_*` calls.

## Risks
Direct inclusion is prohibited and guarded. Rwlocks are spin-based on non-RT and must not protect sleeping sections. IRQ-save macro semantics differ slightly for UP/non-debug paths but preserve type checking.

## Test/Build Signals
Build SMP, UP, debug spinlock, lockdep, and architecture inline variants. Runtime checks should cover trylock failure, IRQ/bh state restoration, lockdep nested writes, and architecture contention reporting.
