# Research: sources/linux/include/linux/spinlock_types_raw.h

## Purpose
This header defines `raw_spinlock_t`, the non-sleeping spinlock storage used by low-level code and as the backing lock for regular spinlocks on non-RT kernels.

## Important APIs/Data Structures
The central data structure is `struct raw_spinlock`, containing `arch_spinlock_t raw_lock` plus optional debug fields such as `magic`, `owner_cpu`, `owner`, and optional `dep_map`. Macros include `SPINLOCK_MAGIC`, `SPINLOCK_OWNER_INIT`, `__RAW_SPIN_LOCK_INITIALIZER()`, `__RAW_SPIN_LOCK_UNLOCKED()`, and `DEFINE_RAW_SPINLOCK()`.

## Control Flow
There is no runtime control flow. The preprocessor composes a static initializer according to enabled debug and lockdep options.

## Dependencies
It depends on architecture `spinlock_types.h` for `arch_spinlock_t`, and on lockdep type definitions when lock dependency checking is enabled.

## Integration Points
`spinlock_types.h` and `spinlock.h` use this file to provide raw lock storage before API wrappers are built. Architecture spinlock operations act on the `raw_lock` member.

## Risks
Raw spinlocks must not sleep and remain hard synchronization primitives on RT. Direct field access is risky because debug and lockdep fields are optional and configuration-specific.

## Test/Build Signals
Compile with debug spinlocks and lockdep enabled and disabled. Static initializer users should build across all supported architectures because `arch_spinlock_t` layout is architecture-defined.
