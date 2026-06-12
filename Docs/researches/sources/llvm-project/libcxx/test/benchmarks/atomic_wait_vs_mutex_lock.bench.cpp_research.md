# Research: sources/llvm-project/libcxx/test/benchmarks/atomic_wait_vs_mutex_lock.bench.cpp

## Purpose
Compares a custom atomic-wait lock against `std::mutex`/`std::unique_lock` with 15 worker threads repeatedly locking and unlocking.

## Important APIs/Data Structures
Defines RAII `AtomicLock` over `std::atomic<bool>` using `wait`, `compare_exchange_weak`, and `notify_all`; the generic harness accepts a lock state and lock type.

## Control Flow
Worker jthreads wait on a start flag, run `state.range(0)` scoped lock constructions, then increment `done_count`. The benchmark registers atomic-wait and mutex variants over ranges 1<<10 to 1<<20.

## Dependencies
Depends on C++20 atomics with wait/notify, stop tokens, jthreads, pthread scheduling helpers, Google Benchmark, and `make_test_thread.h`.

## Integration Points
Integrates with the dry-run-only atomic wait benchmark group and the shared `atomic_wait_helper.h` policies.

## Risks
This is a contention benchmark and is highly scheduler-dependent. It is marked dry-run only and excludes work inside the critical section.

## Test/Build Signals
Signals include `REQUIRES: enable-benchmarks=dry-run`, successful thread creation, and completion of all waiter/notifier coordination loops.
