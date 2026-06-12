# Research: sources/linux/kernel/locking/percpu-rwsem.c

## Purpose
Implements per-CPU reader/writer semaphores optimized for very cheap readers and slower exclusive writers that wait for all per-CPU reader counts to drain.

## Important APIs/Data Structures
- Exports `__percpu_init_rwsem()`, `percpu_free_rwsem()`, `__percpu_down_read()`, `percpu_is_read_locked()`, `percpu_down_write()`, and `percpu_up_write()`.
- `struct percpu_rw_semaphore` contains per-CPU `read_count`, `rcu_sync rss`, `rcuwait writer`, a wait queue, atomic `block`, and optional lockdep map.
- `percpu_rwsem_wake_function()` is a custom wait queue callback that attempts acquisition as part of wakeup.
- `per_cpu_sum()` aggregates all reader counters for writer drain checks.

## Control Flow
- Initialization allocates per-CPU counters, initializes RCU sync, writer wait, wait queue, block flag, and lockdep.
- Reader trylock increments the local CPU counter with preemption disabled, executes a memory barrier, and succeeds if `block` is clear; otherwise it decrements and wakes a writer.
- Reader slow path waits on the shared wait queue, with optional freezer state support.
- Writer acquisition enters `rcu_sync`, sets `block` to exclude new fast readers, may wait in FIFO order, then waits on `rcuwait` until all per-CPU reader counters sum to zero.
- Writer release clears `block` with release ordering, wakes one queued waiter, then exits the RCU sync phase so reader fast paths can resume.

## Dependencies
- Depends on percpu allocation, RCU sync, rcuwait, wait queues, scheduler state, atomic operations, lockdep, and lock tracepoints.
- Reader memory ordering is paired with writer barriers documented as A/B/C/D in comments.

## Integration Points
- Used by subsystems needing scalable read-side exclusion with rare writers.
- Lockdep observes read/write acquisition through rwsem-style annotations.
- Tracepoints identify read and write contention with `LCB_F_PERCPU`.

## Risks
- Correctness depends on subtle ordering between per-CPU increments, `block`, and writer summation.
- Writers are intentionally slower and can stall while waiting for all possible CPUs to report no active readers.
- Wake function does acquisition during wakeup; changes to wait queue semantics can affect FIFO fairness.
- Freeing must only happen after users are gone; `read_count = NULL` is a use-after-free tripwire, not synchronization.

## Test/Build Signals
- Build with lockdep and RCU debug options.
- Exercise read-heavy workloads, writer contention, freezer-enabled reads, and allocation/free error paths.
- Trace contention and lockdep reports should remain clean under concurrent readers and writers.
