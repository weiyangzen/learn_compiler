# Research: sources/gcc/libgomp/config/linux/ptrlock.h

## Purpose
Defines the Linux pointer-lock abstraction used for single-writer publication with cheap atomic fast paths.

## Important APIs/Data Structures
- `typedef void *gomp_ptrlock_t;`
- Inline functions: `gomp_ptrlock_init`, `gomp_ptrlock_get`, `gomp_ptrlock_set`, `gomp_ptrlock_destroy`.
- External slow paths: `gomp_ptrlock_get_slow`, `gomp_ptrlock_set_slow`.
- Documented states: `0` initial, `1` owned for initialization, `2` waiter present, `>2` valid pointer.

## Control Flow
- `gomp_ptrlock_get` first acquires the current pointer; if already published (`>2`) it returns immediately.
- If the value is `0`, it CASes to `1` and returns `NULL`, signaling the caller to initialize and later publish.
- Any other non-published state falls into `gomp_ptrlock_get_slow`.
- `gomp_ptrlock_set` exchanges in the final pointer and wakes waiters unless the previous state was the private owner sentinel `1`.

## Dependencies
- Uses GCC atomic builtins and libgomp memory-model macros.
- Requires slow-path implementations from `ptrlock.c`.

## Integration Points
- Used where libgomp wants one thread to initialize shared state lazily while others wait for publication.

## Risks
- The API contract forbids publishing `NULL`; callers must respect that invariant.
- The sentinel scheme assumes pointer alignment and is less obvious than a mutex-protected structure.

## Test/Build Signals
- Header compiles as part of Linux synchronization code.
- Lazy-init stress tests are the best runtime signal for correctness.
