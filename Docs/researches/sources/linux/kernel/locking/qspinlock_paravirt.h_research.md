# Research: sources/linux/kernel/locking/qspinlock_paravirt.h

## Purpose
Implements paravirtualized queued spinlocks, replacing prolonged guest spinning with hypervisor wait/kick operations while preserving queued spinlock fairness under contention.

## Important APIs/Data Structures
- Must be included only while `_GEN_PV_LOCK_SLOWPATH` is defined.
- Defines `_Q_SLOW_VAL`, `PV_PREV_CHECK_MASK`, `enum vcpu_state`, and `struct pv_node`.
- Provides `pv_hybrid_queued_unfair_trylock()`, `set_pending()`, `trylock_clear_pending()`, `__pv_init_lock_hash()`, `pv_hash()`, `pv_unhash()`, `pv_init_node()`, `pv_wait_node()`, `pv_kick_node()`, `pv_wait_head_or_lock()`, `__pv_queued_spin_unlock_slowpath()`, and `__pv_queued_spin_unlock()`.
- `pv_lock_hash` maps a contended lock address to the halted PV node that must be kicked on unlock.

## Control Flow
- Incoming PV waiters may briefly use unfair lock stealing while no queued head has set the pending bit.
- Queue nodes track vCPU state. A node waiting behind another may halt early if its predecessor is not running.
- The queue head sets the pending bit to prevent stealing, tries to acquire, then hashes itself and marks the lock `_Q_SLOW_VAL` before halting.
- Unlock fast path clears a normal locked byte. If it sees `_Q_SLOW_VAL`, it unhashes the blocked node, releases the lock, and kicks the target vCPU.
- `__pv_init_lock_hash()` allocates hash buckets during early paravirt spinlock initialization.

## Dependencies
- Depends on hash helpers, memblock/large system hash allocation, debug locks, `pv_wait()`, `pv_kick()`, architecture PV qspinlock thunks, qspinlock bit layout, and lock event counters.
- Included by `qspinlock.c` during recursive PV slow-path generation.

## Integration Points
- Architecture code supplies hypercalls and may supply `__pv_queued_spin_unlock` assembly/thunk glue.
- `qspinlock_stat.h` can wrap `pv_wait()` and `pv_kick()` to measure latency.
- The PV hash table is shared by lock slow path and unlock slow path.

## Risks
- Hash table correctness is critical: unlock assumes `_Q_SLOW_VAL` implies exactly one hash entry.
- Lock memory may be freed after release but before kick; code deliberately uses only the retained `pv_node` after releasing.
- Ordering between hashing, setting `_Q_SLOW_VAL`, unhashing, and waking is subtle and documented with barrier pairs.
- Hybrid unfair stealing improves light contention performance but must stop once pending is set to avoid starvation.

## Test/Build Signals
- Build with `CONFIG_PARAVIRT_SPINLOCKS` and architecture PV qspinlock support.
- Boot guests with and without `nopvspin`.
- Validate under virtual CPU overcommit using lock event counters for wait, kick, wake latency, hash hops, stealing, and spurious wakeups.
