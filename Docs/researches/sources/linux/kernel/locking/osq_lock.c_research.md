# Research: sources/linux/kernel/locking/osq_lock.c

## Purpose
Implements optimistic spin queues, an MCS-like per-CPU queue used by sleeping locks such as mutexes and rwsems to serialize optimistic spinners before they block.

## Important APIs/Data Structures
- Exports `osq_lock()` and `osq_unlock()` through `<linux/osq_lock.h>`.
- `struct optimistic_spin_node` holds `next`, `prev`, `locked`, and encoded CPU state.
- `osq_node` is a per-CPU shared-aligned node, safe because callers spin with preemption disabled and sleeping locks are not interrupt-context locks.
- `encode_cpu()`, `decode_cpu()`, and `node_cpu()` map between CPU numbers and lock tail values, reserving zero for unlocked.
- `osq_wait_next()` stabilizes successor discovery during unlock or cancellation.

## Control Flow
- `osq_lock()` initializes the current CPU node and atomically swaps it into `lock->tail`.
- If the queue was empty, acquisition succeeds immediately.
- Otherwise the node links after the previous CPU's node and waits for `node->locked`, `need_resched()`, or previous-vCPU preemption.
- On cancellation, the code unlinks from the middle of the queue in three steps: stabilize previous, stabilize next or tail, then reconnect neighbors.
- `osq_unlock()` clears an uncontended tail directly, otherwise finds the next node and sets its `locked` flag.

## Dependencies
- Depends on percpu storage, scheduler state, SMP CPU IDs, atomic tail operations, memory barriers, and `vcpu_is_preempted()`.
- Used by mutex and rwsem optimistic spinning paths.

## Integration Points
- `mutex.c` uses OSQ to prevent stampedes of mutex spinners.
- `rwsem.c` uses OSQ to serialize optimistic writer spinners.
- Architecture monitor-wait implementations can influence the wait loop through `smp_cond_load_relaxed()`.

## Risks
- Queue cancellation races with unlock and neighboring cancellations; ordering comments describe required barriers.
- Per-CPU node reuse assumes preemption disabled and no interrupt-context nesting for these sleeping lock paths.
- Incorrect tail encoding or CPU hotplug assumptions could corrupt queue links.
- Excessive spinning can hurt latency; `need_resched()` and vCPU preemption checks are key escape paths.

## Test/Build Signals
- Build with `CONFIG_MUTEX_SPIN_ON_OWNER` and `CONFIG_RWSEM_SPIN_ON_OWNER`.
- Stress contended mutex/rwsem workloads under SMP, preemption, virtualization, and CPU hotplug scenarios.
- Lockup detectors and performance counters are useful signals for missed cancellation or unfair spinning bugs.
