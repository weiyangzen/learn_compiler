# Research: sources/linux/include/linux/mutex_types.h

## Purpose
This header defines the storage layout of `struct mutex` for normal kernels and PREEMPT_RT kernels. It separates type definitions from the operational mutex API in `linux/mutex.h`.

## Important APIs/Data Structures
- Non-RT `context_lock_struct(mutex)` contains `owner`, `wait_lock`, optional optimistic spinning queue `osq`, `first_waiter`, optional debug `magic`, and optional lockdep map.
- PREEMPT_RT `context_lock_struct(mutex)` contains `struct rt_mutex_base rtmutex` plus optional lockdep map.
- The surrounding comments document strict mutex semantics, including single owner, owner-only unlock, no recursive locking, and no interrupt-context usage.

## Control Flow
There is no executable flow. Compile-time configuration chooses between the non-RT atomic-owner/raw-spinlock layout and the RT rtmutex-backed layout.

## Dependencies
The header depends on atomic, lockdep type, optimistic spin queue, spinlock type, and generic type headers. The PREEMPT_RT branch additionally includes `linux/rtmutex.h`.

## Integration Points
`linux/mutex.h` consumes this type definition to build initializers and function declarations. Lock debugging, lockdep, optimistic spinning, and RT locking all attach their state directly to this struct layout.

## Risks
The struct is an internal synchronization primitive layout; external code must not copy, memset, or manually initialize it. Conditional fields mean assumptions about size or members are configuration-specific. Misusing the object can break lockdep/debug tracking or RT semantics.

## Test/Build Signals
Build matrix coverage across `CONFIG_PREEMPT_RT`, `CONFIG_MUTEX_SPIN_ON_OWNER`, `CONFIG_DEBUG_MUTEXES`, and `CONFIG_DEBUG_LOCK_ALLOC` is the main signal. Runtime validation comes indirectly through mutex API tests and lock debugging.
