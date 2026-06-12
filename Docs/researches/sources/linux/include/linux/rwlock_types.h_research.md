# Research: sources/linux/include/linux/rwlock_types.h

## Purpose
This header defines the `rwlock_t` type and initializers for both regular spin-based builds and PREEMPT_RT builds.

## Important APIs/Data Structures
On non-RT builds, `rwlock_t` contains `arch_rwlock_t raw_lock` plus optional debug magic/owner and lockdep map. On RT builds, `rwlock_t` contains `struct rwbase_rt`, an atomic readers field, and optional lockdep map. Important macros are `RW_DEP_MAP_INIT`, `__RW_LOCK_UNLOCKED()`, `DEFINE_RWLOCK()`, and `RWLOCK_MAGIC`.

## Control Flow
There is no runtime control flow here beyond static initialization. The selected structure layout and initializer are chosen by `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_SPINLOCK`, and `CONFIG_DEBUG_LOCK_ALLOC`.

## Dependencies
The file must be included through `spinlock_types.h`. Non-RT layout depends on architecture rwlock types. RT layout includes `linux/rwbase_rt.h`.

## Integration Points
All rwlock APIs consume the `rwlock_t` defined here. Static lock declarations through `DEFINE_RWLOCK()` and initializer macros depend on this file.

## Risks
Direct inclusion is rejected. Layout differs substantially between RT and non-RT, so code must treat `rwlock_t` as opaque and use public helpers. Debug owner/magic fields exist only in debug configurations.

## Test/Build Signals
Build non-RT, PREEMPT_RT, debug spinlock, and lockdep configurations. Compile-time coverage of static initializers and runtime lockdep/debug checks are the primary signals.
