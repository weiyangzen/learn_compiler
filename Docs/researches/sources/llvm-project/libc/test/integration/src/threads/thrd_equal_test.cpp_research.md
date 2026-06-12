# Research: sources/llvm-project/libc/test/integration/src/threads/thrd_equal_test.cpp

## Purpose
Hermetic integration test for C11 `thrd_equal`, verifying that a created child thread is distinct from the main thread and that `thrd_current` inside the child compares equal to the `thrd_t` returned by `thrd_create`.

## Important APIs/data structures
Uses `thrd_t`, `mtx_t`, `thrd_create`, `thrd_current`, `thrd_equal`, `thrd_join`, and mutex operations through `LIBC_NAMESPACE`. Global `child_thread` and `mutex` coordinate deterministic comparison.

## Control flow
`TEST_MAIN` initializes and locks a mutex, records the main thread, starts a child, checks inequality with the main thread, publishes `child_thread`, unlocks, joins, then checks the child wrote a nonzero equality result.

## Dependencies
Depends on libc thread and mutex wrappers plus `test/IntegrationTest/test.h` assertions.

## Integration points
Exercises the integration test runner and libc's C11 threads ABI against real scheduler behavior.

## Risks
The test relies on mutex ordering to avoid a race on the global `child_thread`; failures could indicate either thread identity bugs or synchronization regressions.

## Test/build signals
Success requires `thrd_success`, child return value `0`, and nonzero `thrd_equal(child_thread, thrd_current())`.
