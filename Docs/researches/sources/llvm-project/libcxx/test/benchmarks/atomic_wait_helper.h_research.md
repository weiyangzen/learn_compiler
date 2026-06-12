# Research: sources/llvm-project/libcxx/test/benchmarks/atomic_wait_helper.h

## Purpose
Provides shared helper types and notify policies for atomic wait benchmarks.

## Important APIs/Data Structures
Defines `HighPrioTask`, `NumHighPrioTasks`, `NumWaitingThreads`, `NumberOfAtomics`, `KeepNotifying`, and `NotifyEveryNus<N>`.

## Control Flow
`HighPrioTask` constructs a SCHED_FIFO pthread that spins until an atomic stop flag is set, then joins in the destructor. Notify policies repeatedly increment an atomic and call `notify_all`, either continuously or after busy-waiting for N microseconds.

## Dependencies
Depends on C++20 atomics with wait/notify, stop tokens, jthreads, pthread scheduling helpers, Google Benchmark, and `make_test_thread.h`.

## Integration Points
Integrates with the dry-run-only atomic wait benchmark group and the shared `atomic_wait_helper.h` policies.

## Risks
High-priority pthread creation can fail and throws `runtime_error`. Busy waiting and scheduler policy make results platform-sensitive and potentially disruptive outside dry-run benchmark use.

## Test/Build Signals
Signals include `REQUIRES: enable-benchmarks=dry-run`, successful thread creation, and completion of all waiter/notifier coordination loops.
