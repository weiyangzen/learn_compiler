# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/support/ThreadingTests.cpp

## Purpose
This file tests clangd threading helpers, including task scheduling, memoization under concurrency, deterministic memoization behavior, and periodic throttling.

## Important APIs/data structures
Important APIs include `AsyncTaskRunner`, `Notification`, `Memoize`, `PeriodicThrottler`, `llvm::DenseMap`, mutexes, atomics, and gtest fixtures via `ThreadingTest`.

## Control flow
The task-runner test schedules asynchronous work and waits for notifications/destruction behavior. Memoization tests call memoized functions from multiple paths and assert cached results, single computation behavior, and deterministic returned values. The throttler test exercises degenerate timing cases: first call allowed, delayed start denied, and zero-period always allowed.

## Dependencies
It depends on `support/Threading.h`, LLVM `DenseMap`, chrono, mutex, atomics/threads through the support library, and gtest/gmock.

## Integration points
These helpers support clangd background work and cache-once computations. Their behavior affects request scheduling, worker shutdown, and avoiding duplicate expensive computations.

## Risks
Concurrency bugs can cause races, duplicate computations, deadlocks, or tasks running after owning objects have shut down. `PeriodicThrottler` is time-sensitive and only lightly testable without a mocked clock.

## Test/build signals
Passing indicates core threading helper contracts hold under the tested synchronous and concurrent scenarios; timing coverage remains intentionally minimal.
