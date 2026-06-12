# Research: sources/linux/include/linux/spinlock_types.h

## Purpose
This header defines the public `spinlock_t` type and initialization macros, selecting either raw-spinlock-backed regular spinlocks for non-RT kernels or RT-specific lock storage for PREEMPT_RT.

## Important APIs/Data Structures
The primary type is `spinlock_t`. Non-RT builds embed `raw_spinlock_t rlock`; RT builds embed `struct rt_mutex_base lock`, optional `break_lock`, and optional `dep_map`. Macros include `__SPIN_LOCK_INITIALIZER()`, `__SPIN_LOCK_UNLOCKED()`, `__LOCAL_SPIN_LOCK_UNLOCKED()`, and `DEFINE_SPINLOCK()`.

## Control Flow
The preprocessor first includes raw spinlock types, then branches on `CONFIG_PREEMPT_RT`. Non-RT definitions wrap raw lock initializers. RT definitions initialize an RT mutex base and optionally a lockdep map.

## Dependencies
It depends on `spinlock_types_raw.h`, `lockdep_types.h`, and RT mutex base definitions when `CONFIG_PREEMPT_RT` is enabled.

## Integration Points
This file is pulled in by `spinlock.h` before APIs are declared, giving all later wrappers a consistent `spinlock_t` shape for the current kernel configuration.

## Risks
The layout and behavior of `spinlock_t` are config-dependent. Code must avoid peeking into fields directly and should not assume raw spinlock semantics on RT.

## Test/Build Signals
Useful build signals are non-RT, PREEMPT_RT, and debug lock allocation variants. Struct initializer users should compile cleanly in all of those configurations.
