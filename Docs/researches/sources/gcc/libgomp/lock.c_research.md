# Research: sources/gcc/libgomp/lock.c

## Purpose
`lock.c` provides the generic implementation of public OpenMP lock primitives in terms of `gomp_mutex_t`. It is not built as a standalone translation unit; platform-specific lock sources include it.

## Important APIs/Data Structures
- Non-nested lock operations: `gomp_init_lock_30`, `gomp_destroy_lock_30`, `gomp_set_lock_30`, `gomp_unset_lock_30`, `gomp_test_lock_30`.
- Nested lock operations: `gomp_init_nest_lock_30`, `gomp_destroy_nest_lock_30`, `gomp_set_nest_lock_30`, `gomp_unset_nest_lock_30`, `gomp_test_nest_lock_30`.
- Uses `omp_lock_t` as a direct alias of `gomp_mutex_t` for non-recursive locks.
- Nested lock state uses fields `lock`, `owner`, and `count` inside `omp_nest_lock_t`.

## Control Flow
- Non-nested lock functions are thin wrappers around mutex init/destroy/lock/unlock.
- `gomp_test_lock_30` performs an atomic compare-exchange directly on the lock object and returns whether acquisition succeeded.
- Nested locks are zero-initialized with `memset`, then track ownership by storing `gomp_icv(true)` as an identity token.
- `gomp_set_nest_lock_30` acquires the underlying mutex only on the first entry by a different owner and increments a recursion count.
- `gomp_unset_nest_lock_30` decrements the recursion count and releases the mutex when the count reaches zero.

## Dependencies
- Included from target-specific files under `config/`, so it depends on the surrounding include context for the concrete mutex implementation.
- Uses `libgomp.h` and `string.h`.

## Integration Points
- Backing implementation for C OpenMP lock APIs and the Fortran lock wrappers in `fortran.c`.
- Its non-standalone include model lets each platform reuse the same high-level behavior while supplying target-specific low-level lock definitions.

## Risks
- Owner tracking uses the address of the current ICV block as the recursion identity; that assumes stable per-thread/task identity for nested-lock ownership checks.
- `gomp_destroy_nest_lock_30` is intentionally empty, so any hidden platform resource in nested locks would need to be encoded elsewhere.
- Because the file is `#include`d rather than compiled directly, include-order or macro mistakes can be subtle.

## Test/Build Signals
- Build signal is mostly successful inclusion from platform-specific lock sources.
- Atomic test-lock behavior and recursive nested-lock ownership are the key runtime branches to cover.
- The comment explicitly warns that the file is not meant to be compiled on its own, which is an important integration constraint.
