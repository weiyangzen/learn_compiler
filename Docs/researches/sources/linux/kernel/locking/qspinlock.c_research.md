# Research: sources/linux/kernel/locking/qspinlock.c

## Purpose
Implements the queued spinlock slow path: a compact 32-bit spinlock that combines a lock byte, pending bit, and compressed MCS queue tail. It also recursively generates paravirtualized slow-path code when `CONFIG_PARAVIRT_SPINLOCKS` is enabled.

## Important APIs/Data Structures
- Exports `queued_spin_lock_slowpath()`, or aliases it to `native_queued_spin_lock_slowpath()` for paravirt builds.
- Per-CPU `qnodes[_Q_MAX_NODES]` provide MCS queue nodes for task, softirq, hardirq, and NMI nesting.
- Uses helpers from `qspinlock.h`: `encode_tail()`, `decode_tail()`, `grab_mcs_node()`, `xchg_tail()`, `clear_pending_set_locked()`, and `set_locked()`.
- Paravirt callback hooks are `pv_init_node()`, `pv_wait_node()`, `pv_kick_node()`, and `pv_wait_head_or_lock()`.
- `nopvspin` early parameter disables paravirt spinlock behavior where supported by architecture code.

## Control Flow
- Slow path first handles pending-bit handoff and may set the pending bit to acquire without entering the MCS queue.
- If contention is visible, the caller allocates a per-CPU qnode, initializes it, and atomically publishes a compressed tail.
- If a predecessor exists, the node links through `prev->next` and waits for MCS handoff.
- The queue head waits for lock and pending bits to clear, then either clears the tail and locks if alone or sets the lock byte and wakes the next queued node.
- With paravirt enabled, the file is included a second time under `_GEN_PV_LOCK_SLOWPATH`, replacing native hooks with halt/kick-aware PV hooks from `qspinlock_paravirt.h`.

## Dependencies
- Depends on architecture qspinlock definitions, MCS spinlocks, percpu storage, prefetching, hardirq context, lock tracepoints, lock event counters, and optional paravirt spinlock hooks.
- `virt_spin_lock()` can provide a virtualization-specific bypass before queueing.

## Integration Points
- Called by architecture/generic queued spinlock fast paths when immediate acquisition fails.
- `qspinlock_paravirt.h` supplies PV lock and unlock behavior for guests.
- `qspinlock_stat.h` instruments lock events when enabled.
- Tracepoints mark spin contention around MCS queueing.

## Risks
- Correctness relies on compact bit-field transitions in one atomic word; tail, pending, and lock updates must remain synchronized.
- `_Q_MAX_NODES` fallback handles excessive nesting by spinning directly, which is safe but can hurt fairness.
- Recursive inclusion for PV generation is unusual and easy to break with unguarded globals or static definitions.
- Memory barriers around node initialization, tail publication, and lock acquisition are essential for queue integrity.

## Test/Build Signals
- Build native and `CONFIG_PARAVIRT_SPINLOCKS` configurations across supported architectures.
- Stress heavy spinlock contention, nested interrupt contexts, and virtualization overcommit.
- Lock event counters, tracepoints, and lockup detectors indicate fairness, latency, and queue corruption issues.
