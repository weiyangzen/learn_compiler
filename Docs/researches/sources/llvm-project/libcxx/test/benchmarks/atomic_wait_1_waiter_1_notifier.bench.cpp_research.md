# Research: sources/llvm-project/libcxx/test/benchmarks/atomic_wait_1_waiter_1_notifier.bench.cpp

## Purpose
Benchmarks one atomic waiter paired with one notifier under different notify policies and optional high-priority CPU pressure.

## Important APIs/Data Structures
Uses `KeepNotifying`, `NotifyEveryNus<N>`, and `NumHighPrioTasks<N>` from `atomic_wait_helper.h`, plus `support::make_test_jthread` and Google Benchmark.

## Control Flow
The benchmark creates optional high-priority spinner tasks, one atomic counter, and a notifier jthread. Each timed iteration performs `state.range(0)` cycles of load-relaxed and `atomic::wait(old)`.

## Dependencies
Depends on C++20 atomics with wait/notify, stop tokens, jthreads, pthread scheduling helpers, Google Benchmark, and `make_test_thread.h`.

## Integration Points
Integrates with the dry-run-only atomic wait benchmark group and the shared `atomic_wait_helper.h` policies.

## Risks
The file is marked `REQUIRES: enable-benchmarks=dry-run` because it is expensive. High-priority pthread creation may fail without scheduler privileges, causing helper construction to throw.

## Test/Build Signals
Signals include `REQUIRES: enable-benchmarks=dry-run`, successful thread creation, and completion of all waiter/notifier coordination loops.
