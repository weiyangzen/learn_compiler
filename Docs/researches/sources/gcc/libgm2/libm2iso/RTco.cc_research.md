# Research: sources/gcc/libgm2/libm2iso/RTco.cc

## Purpose
This file implements a low-level concurrency substrate for ISO Modula-2 runtime code. It provides thread creation, cooperative transfer between threads, semaphore-like wait/signal primitives, interrupt-level tracking, and a `pselect` wrapper, all backed by POSIX threads and GCC's `gthr` abstraction.

## Important APIs/data structures
- Thread control block: `threadCB` with `proc`, `pthread_t p`, `tid`, `interruptLevel`, `run_counter`, `value`, `waiting`.
- Semaphore record: `threadSem` with `counter`, `waiting`, `sem_value`.
- Global state: `threadArray`, `semArray`, `nThreads`, `nSemaphores`, `lock`, `initialized`.
- Exported APIs: `wait`, `signal`, `initSemaphore`, `currentThread`, `currentInterruptLevel`, `turnInterrupts`, `initThread`, `transfer`, `select`, `init`.
- Failure path: `m2iso_M2RTS_HaltC`.

## Control flow
Initialization is lazy. `EXPORT(init)` sets up the single global mutex, allocates fixed-size pools when `POOL` is enabled, and records the main thread in `threadArray[0]`. Semaphore creation allocates a `threadSem`, initializes its condition variable and count, and returns an integer ID. `wait` and `signal` route through `waitSem` and `signalSem`, both serialized by the single global mutex.

Thread creation allocates a new `threadCB`, initializes per-thread condition state, optionally sets the pthread stack size, and spawns `execThread`. New threads start inside `execThread`, block until signaled if necessary, then run the supplied procedure and unconditionally halt if that procedure ever returns. `transfer` performs a cooperative context handoff: it records the current thread ID in `*p1`, signals the destination thread if needed, then blocks the current thread on its own condition variable unless a signal was already buffered in `value`. `select` is a thin pass-through to `pselect`.

## Dependencies
- `config.h`, POSIX headers, `pthread.h`, `sys/select.h`, `unistd.h`.
- GCC threading abstraction header `gthr.h`.
- `m2rts.h` for `m2iso_M2RTS_HaltC` and runtime registration.

## Integration points
- Built into `libm2iso` as the runtime's coroutine/thread bridge.
- Registered via `m2iso_M2RTS_RegisterModule`, making it part of runtime-managed module initialization.
- Likely consumed by higher-level ISO modules such as `COROUTINES`, `Preemptive`, or related runtime services listed in the library makefile.

## Risks
- The entire module serializes on one global mutex, which limits scalability and increases the chance of subtle ordering bugs.
- Pools are fixed at `10000` threads and semaphores; exhaustion is fatal.
- `pthread_self()` equality is used linearly to find the current thread, so lookup cost grows with thread count.
- `execThread` assumes user thread procedures never return; if they do, the runtime halts.
- Several invariants are enforced with immediate fatal halts rather than recoverable errors.

## Test/build signals
- Build success requires working pthread and `gthr` support.
- Runtime tests should cover initialization, semaphore round-trips, thread creation, cooperative `transfer`, and the failure cases for self-transfer and missing initialization.
- Because the implementation is heavy on synchronization invariants, stress tests with multiple threads are the main behavioral signal.
