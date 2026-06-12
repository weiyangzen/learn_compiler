# Research: sources/gcc/libgomp/config/accel/sem.h

## Purpose
This header implements a simple accelerator-private counting semaphore using atomics and busy waiting.

## Important APIs/Data Structures
`gomp_sem_t` is an `int`; the API is `gomp_sem_init`, `gomp_sem_destroy`, `gomp_sem_wait`, `gomp_sem_post`, and `gomp_sem_getcount`.

## Control Flow
`gomp_sem_wait` spins until the count is nonzero and then decrements it with compare-exchange. `gomp_sem_post` increments the count atomically, and `gomp_sem_getcount` returns the current nonnegative count or `-1` for negative values.

## Dependencies
It depends on atomic builtins and the libgomp memory-model macros.

## Integration Points
The semaphore is used by accelerator thread-management code such as device worker release paths, providing a light synchronization primitive without host OS services.

## Risks
There is no blocking primitive, fairness policy, or waiter queue, so prolonged contention wastes cycles. The `getcount` contract is also intentionally lossy for negative states.

## Test/Build Signals
Signals include correct producer/consumer synchronization on accelerator workers and clean compilation anywhere the target supports the required atomics.
