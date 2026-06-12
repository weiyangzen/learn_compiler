# Research: sources/linux/include/linux/mutex.h

## Purpose
This is the primary public header for kernel blocking mutexes. It defines initialization macros, debug/lockdep integration, PREEMPT_RT differences, lock/unlock API declarations, and scoped lock guard helpers.

## Important APIs/Data Structures
- `mutex_init()`, `mutex_init_with_key()`, `DEFINE_MUTEX()`, and `__MUTEX_INITIALIZER()` initialize dynamic and static mutexes.
- `mutex_lock*()`, `mutex_trylock*()`, `mutex_unlock()`, `mutex_is_locked()`, `mutex_lock_io()`, and `atomic_dec_and_mutex_lock()` define the main locking API.
- Debug support adds `mutex_destroy()` and lockdep-aware nested APIs.
- `devm_mutex_init()` wires mutex initialization into device-managed cleanup when debug mutexes require destruction.
- `DEFINE_LOCK_GUARD_1()` and related macros provide cleanup-based scoped mutex guards.

## Control Flow
Static mutexes are initialized with architecture/config-specific initializers. Dynamic initialization routes through `__mutex_init()`, which selects lockdep-aware or generic implementations. Locking API names are either direct extern declarations or macros to nested variants depending on `CONFIG_DEBUG_LOCK_ALLOC`. Under `CONFIG_PREEMPT_RT`, mutexes are backed by `rt_mutex_base` instead of the non-RT owner/waiter representation.

## Dependencies
The header depends on current-task, list, spinlock, lockdep, atomic, processor, optimistic spinning, debug-locks, cleanup, and `mutex_types` headers. It also forward-declares `struct device` for devm integration.

## Integration Points
Nearly every sleeping kernel subsystem uses this header. It integrates with lockdep, debug mutex checking, PREEMPT_RT rtmutex semantics, device-managed resources, and cleanup-based guard macros.

## Risks
Mutexes cannot be used in interrupt context, cannot be recursively acquired, and must not be copied or reinitialized while held. The `mutex_trylock()` return convention is spinlock-like: nonzero means acquired. Config-dependent macro expansion can hide nested-lock lockdep behavior from casual readers.

## Test/Build Signals
Build signals come from configuration matrix coverage: normal, `CONFIG_PREEMPT_RT`, `CONFIG_DEBUG_MUTEXES`, and `CONFIG_DEBUG_LOCK_ALLOC`. Runtime signals include lockdep splats, debug mutex misuse reports, trylock behavior, interruptible/killable acquisition paths, and device-managed cleanup behavior.
