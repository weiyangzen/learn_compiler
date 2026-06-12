# Research: sources/llvm-project/libc/test/integration/src/threads/thrd_test.cpp

## Purpose
Integration coverage for `thrd_create` and `thrd_join`, including many simple threads and propagation of a thread function return value.

## Important APIs/data structures
Uses `thrd_t`, `thrd_create`, `thrd_join`, a global `counter`, `thread_count = 1000`, and helper functions `thread_func` and `return_arg`.

## Control flow
`create_and_join` creates 1000 threads that increment a shared counter and then joins each one. `spawn_and_join` starts one thread that returns the integer supplied through its argument. `TEST_MAIN` runs both helpers.

## Dependencies
Depends on libc C11 thread wrappers and `test/IntegrationTest/test.h`.

## Integration points
Stresses basic lifecycle handling in the integration runner without introducing mutexes or condition variables.

## Risks
The global counter is incremented without synchronization, so this test is better at detecting gross thread lifecycle failures than providing a strict data-race-free counter guarantee.

## Test/build signals
Build success plus all `thrd_success` joins and the expected return value from `spawn_and_join` are the main signals.
