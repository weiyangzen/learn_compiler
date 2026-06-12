# Research: sources/linux/tools/testing/selftests/futex/include/atomic.h

## Purpose
Provides minimal GCC builtin atomic helpers for futex tests.

## Important APIs/Data Structures
Defines `atomic_t` with volatile int `val`, `ATOMIC_INITIALIZER`, and helpers `atomic_cmpxchg`, `atomic_inc`, `atomic_dec`, and `atomic_set`.

## Control Flow
All helpers are inline wrappers around `__sync_*` builtins except `atomic_set`, which writes directly.

## Dependencies
Requires GCC/compatible compiler support for legacy `__sync` atomic builtins.

## Integration Points
Used by futex PI/requeue tests for simple cross-thread counters and flags.

## Risks
`atomic_set` is not a full barriered atomic exchange; it is sufficient only where tests do not require stronger ordering.

## Test/Build Signals
Compilation confirms builtin availability; runtime issues would appear as synchronization-sensitive futex test failures.
