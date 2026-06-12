# Research: sources/linux/kernel/locking/rwsem.c

## Purpose
Implements Linux read/write semaphores. Non-RT builds use an atomic count, wait list, owner tracking, handoff, and optimistic spinning. PREEMPT_RT builds map rwsem operations onto `rwbase_rt.c` and rtmutex-backed writer exclusion.

## Important APIs/Data Structures
- Public exports include `__init_rwsem()`, `down_read*()`, `down_write*()`, trylocks, `up_read()`, `up_write()`, `downgrade_write()`, and debug/nested/non-owner variants.
- Non-RT `struct rw_semaphore::count` encodes writer locked, waiters, handoff, read-fail guard, and reader count bits.
- Non-RT `owner` stores writer task or reader-owned hints plus `RWSEM_READER_OWNED` and `RWSEM_NONSPINNABLE`.
- `struct rwsem_waiter` tracks queued reader/writer waiters, task, timeout, and handoff state.
- RT path includes `rtmutex.c` and `rwbase_rt.c` with adapter macros.

## Control Flow
- Non-RT read lock increments the reader bias and succeeds if no read-fail bits are set; otherwise it may steal or queue as a reader.
- Non-RT write lock cmpxchg-acquires when no active readers/writer exist; otherwise it may optimistic-spin through OSQ before queueing.
- Waiters are arranged in a circular list anchored by `first_waiter`; reader phases can wake a bounded batch of queued readers, while writers acquire in queue order with handoff support.
- Unlock read decrements reader count and wakes waiters when the last active reader leaves and waiters remain.
- Unlock write clears owner, clears writer bit, and wakes the appropriate front waiters.
- Downgrade converts writer ownership to reader ownership and wakes queued readers.
- RT path initializes `rwbase_rt` and maps all public APIs to `rwbase_read_*` and `rwbase_write_*` helpers.

## Dependencies
- Depends on scheduler state, signals, wake queues, atomic operations, hung-task blockers, lockdep, lock tracepoints, lock event counters, OSQ, and rtmutex/rwbase code for PREEMPT_RT.
- Public users include memory management and many subsystems requiring sleeping reader/writer locks.

## Integration Points
- Lockdep annotations wrap all public APIs.
- Hung task reporting records reader or writer rwsem blockers.
- `osq_lock.c` supplies non-RT optimistic spinning.
- `rtmutex.c` and `rwbase_rt.c` supply PREEMPT_RT behavior.
- Tracepoints and lock event counters expose contention and optimistic-spin decisions.

## Risks
- Count bit layout is dense; wrong arithmetic can corrupt reader counts, waiter flags, or handoff.
- Reader ownership is partly a debugging/spinning hint and may be stale; code must not treat it as a complete owner set.
- Handoff avoids starvation but can reduce stealing opportunities and must be managed under `wait_lock`.
- Non-RT optimistic spinning has heuristics for reader-owned locks and RT/DL tasks; mistakes affect latency and fairness.
- RT rwsems have different fairness and PI behavior than non-RT rwsems, so config-specific testing matters.

## Test/Build Signals
- Build non-RT and PREEMPT_RT configurations, with `CONFIG_RWSEM_SPIN_ON_OWNER`, `CONFIG_DEBUG_RWSEMS`, hung-task blocker, and lockdep options.
- Run rwsem contention tests, mmap-style workloads, signal-interruptible locking tests, and downgrade/non-owner API tests.
- Monitor lock events such as rwsem wake, sleep, handoff, optimistic-spin success/failure, plus lockdep and hung-task output.
