# Research: sources/linux/include/linux/spinlock_types_up.h

## Purpose
This header defines simplified architecture spinlock and rwlock storage for uniprocessor builds that do not use real SMP lock instructions.

## Important APIs/Data Structures
It defines `arch_spinlock_t` and `arch_rwlock_t` plus `__ARCH_SPIN_LOCK_UNLOCKED` and `__ARCH_RW_LOCK_UNLOCKED`. With debug spinlocks enabled, `arch_spinlock_t` carries an `unsigned int slock`; otherwise it is an empty struct. `arch_rwlock_t` is empty.

## Control Flow
There is no runtime control flow. Configuration controls whether UP spinlocks retain debug state or compile to empty storage.

## Dependencies
It depends on the UP spinlock selection path in `spinlock.h` and is consumed by raw spinlock type definitions.

## Integration Points
This header provides the architecture lock type shape for UP kernels before `spinlock_up.h` defines the corresponding no-op or debug operations.

## Risks
Empty lock storage can expose assumptions in code that takes sizes or addresses of architecture locks. Debug and non-debug UP builds differ, so direct field access is not portable.

## Test/Build Signals
Build UP kernels with and without `CONFIG_DEBUG_SPINLOCK`. The same higher-level spinlock users should compile despite different underlying storage.
