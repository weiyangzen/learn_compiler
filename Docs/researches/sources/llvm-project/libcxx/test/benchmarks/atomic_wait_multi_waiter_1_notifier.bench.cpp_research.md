# Research: sources/llvm-project/libcxx/test/benchmarks/atomic_wait_multi_waiter_1_notifier.bench.cpp

## Purpose
Benchmarks one atomic and one notifier serving multiple waiter threads under varying waiter counts, notify policies, and high-priority CPU pressure.

## Important APIs/Data Structures
Uses helper policy templates, `NumWaitingThreads`, `NumHighPrioTasks`, `std::jthread`, stop tokens, atomic wait/notify, and Google Benchmark.

## Control Flow
A notifier jthread continuously updates one atomic. Waiter threads wait for a start flag, perform `state.range(0)` atomic waits, and increment `done_count`. Each benchmark iteration starts all waiters and yields until every waiter reports completion.

## Dependencies
Depends on C++20 atomics with wait/notify, stop tokens, jthreads, pthread scheduling helpers, Google Benchmark, and `make_test_thread.h`.

## Integration Points
Integrates with the dry-run-only atomic wait benchmark group and the shared `atomic_wait_helper.h` policies.

## Risks
The benchmark is dry-run gated and sensitive to OS scheduling. More waiters and high-priority spinners can make progress highly variable.

## Test/Build Signals
Signals include `REQUIRES: enable-benchmarks=dry-run`, successful thread creation, and completion of all waiter/notifier coordination loops.
