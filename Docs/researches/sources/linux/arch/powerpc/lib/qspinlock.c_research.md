# Research: sources/linux/arch/powerpc/lib/qspinlock.c

## Purpose
This file implements the PowerPC queued spinlock slow path, including lock stealing, MCS-style queueing, paravirtual yield heuristics, sleepy-lock propagation, and debugfs tuning hooks.

## Important APIs/Data Structures
The core data structures are `struct qnode`, `struct qnodes`, and the per-CPU `qnodes` array. The main public API is `queued_spin_lock_slowpath()`, with `pv_spinlocks_init()` and numerous debugfs setters/getters as secondary interfaces. Key helpers include `publish_tail_cpu()`, `trylock_clean_tail()`, `try_to_steal_lock()`, `queued_spin_lock_mcs_queue()`, `yield_to_locked_owner()`, and `yield_to_prev()`.

## Control Flow
The slow path first attempts lock stealing unless configuration disables it. If stealing fails, the caller publishes an MCS node in the lock tail, links behind the previous waiter, and spins or yields until it reaches the queue head. The head waiter then spins on the lock word, optionally marks the lock sleepy, may set `_Q_MUST_Q_VAL` after enough iterations, and finally acquires the lock with tail cleanup. Unlocking the next waiter is done by setting `next->locked`. Paravirtual logic can yield to preempted owners or predecessors and optionally prod preempted vCPUs. Debugfs handlers allow runtime adjustment of spin and yield heuristics.

## Dependencies
It depends on `asm/qspinlock.h`, paravirtual preemption hooks, per-CPU state, lock contention tracepoints, NUMA topology, and debugfs.

## Integration Points
The makefile builds this object only for queued-spinlock SMP configurations. It is the architecture implementation behind generic kernel locking on those systems.

## Risks
This file is deeply concurrency-sensitive. Memory ordering, queue-node lifetime, fairness knobs, and paravirtual heuristics all interact. The debugfs controls explicitly change algorithm assumptions and therefore use `synchronize_rcu()` in critical transitions.

## Test/Build Signals
The exported slow path, tracepoint hooks, and optional debugfs interface are the main runtime signals. Build inclusion requires both `CONFIG_PPC_QUEUED_SPINLOCKS` and `CONFIG_SMP`.
