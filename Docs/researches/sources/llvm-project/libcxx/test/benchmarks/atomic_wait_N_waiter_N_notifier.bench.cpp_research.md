# Research: sources/llvm-project/libcxx/test/benchmarks/atomic_wait_N_waiter_N_notifier.bench.cpp

## Purpose
Benchmarks N atomics with N waiter threads and N notifier threads across atomics counts, notify policies, and high-priority load.

## Important APIs/Data Structures
Uses `NumberOfAtomics`, `NumHighPrioTasks`, `KeepNotifying`, `NotifyEveryNus`, `std::jthread`, `atomic::wait`, `notify_all`, and `support::make_test_jthread`.

## Control Flow
Notifier threads repeatedly notify their assigned atomic. Waiter threads block on a start flag, perform a loop of atomic waits, then increment `done_count`. The benchmark iteration bumps `start_flag`, notifies all waiters, and yields until all are done.

## Dependencies
Depends on C++20 atomics with wait/notify, stop tokens, jthreads, pthread scheduling helpers, Google Benchmark, and `make_test_thread.h`.

## Integration Points
Integrates with the dry-run-only atomic wait benchmark group and the shared `atomic_wait_helper.h` policies.

## Risks
Thread coordination and scheduler noise dominate. The source includes pthread/sched headers and is gated as dry-run only because the matrix is expensive.

## Test/Build Signals
Signals include `REQUIRES: enable-benchmarks=dry-run`, successful thread creation, and completion of all waiter/notifier coordination loops.
