# Research: sources/gcc/libgomp/config/posix/ptrlock.h

## Purpose
Defines a simple mutex-backed pointer publication lock for the generic POSIX runtime.

## Important APIs/Data Structures
- `typedef struct { void *ptr; gomp_mutex_t lock; } gomp_ptrlock_t;`
- Inline APIs: `gomp_ptrlock_init`, `gomp_ptrlock_get`, `gomp_ptrlock_set`, `gomp_ptrlock_destroy`.

## Control Flow
- `gomp_ptrlock_get` first returns immediately if `ptr` is non-null.
- Otherwise it acquires the mutex, rechecks `ptr`, and either returns it or returns `NULL` while keeping the mutex held for the initializer.
- `gomp_ptrlock_set` stores the pointer and unlocks the mutex, handing publication to waiting readers.

## Dependencies
- Relies on `gomp_mutex_t` from the platform mutex header.

## Integration Points
- Used for lazy initialization paths on generic POSIX targets where the Linux sentinel/futex pointer-lock optimization is not available.

## Risks
- The contract is subtle: a caller that receives `NULL` from `gomp_ptrlock_get` owns the lock and must eventually call `gomp_ptrlock_set`.
- Forgetting to publish and unlock would deadlock future callers.

## Test/Build Signals
- Build signal is successful inlining with the selected mutex type.
- Runtime signal is correct lazy initialization under concurrent access.
