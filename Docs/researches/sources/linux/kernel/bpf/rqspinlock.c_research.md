# Research: sources/linux/kernel/bpf/rqspinlock.c

## Purpose
This file implements resilient queued spin locks for BPF kfunc users. It extends qspinlock-style locking with per-CPU held-lock tracking, AA and common ABBA deadlock detection, bounded wait timeouts, violation reporting through BPF streams, and BTF-registered kfuncs for regular and irqsave lock/unlock pairs.

## Important APIs and Data Structures
`rqspinlock_held_locks` is a per-CPU `struct rqspinlock_held` table exported for lock acquisition bookkeeping. `struct rqspinlock_timeout` stores timeout end time, duration, last check time, and spin amortization state. `resilient_tas_spin_lock()` is the fallback test-and-set lock path. With `CONFIG_QUEUED_SPINLOCKS`, `resilient_queued_spin_lock_slowpath()` implements the queued slow path using per-CPU `struct qnode rqnodes[_Q_MAX_NODES]`. The BPF-facing kfuncs are `bpf_res_spin_lock()`, `bpf_res_spin_unlock()`, `bpf_res_spin_lock_irqsave()`, and `bpf_res_spin_unlock_irqrestore()`.

## Control Flow
The deadlock helpers first check self-recursion with `check_deadlock_AA()` and periodically scan other CPUs in `check_deadlock_ABBA()` while `check_timeout()` enforces elapsed-time limits. The TAS fallback repeatedly attempts `atomic_try_cmpxchg()` and releases the held-lock entry on timeout or deadlock. The queued slow path follows qspinlock states: it handles pending-bit optimistic spinning, queues into MCS nodes under contention, waits for predecessor handoff, waits for locked/pending bits to clear, then claims the lock and signals the next waiter. Timeout recovery either clears pending state or tears down the tail and wakes the queued successor with `RES_TIMEOUT_VAL`. The BPF kfunc wrappers disable preemption, optionally save interrupts, call `res_spin_lock()`, and report failures before restoring execution state.

## Dependencies
The file depends on qspinlock internals from `../locking/qspinlock.h`, MCS spinlock helpers, qspinlock lock event counters, `asm/rqspinlock.h`, per-CPU storage, atomic operations, timekeeping, IRQ/preemption primitives, BTF kfunc registration, and `bpf_stream_stage()` helpers for diagnostic output.

## Integration Points
The exported slow paths are used by the resilient spinlock architecture wrapper selected by `asm/rqspinlock.h`. BPF programs reach this implementation through registered kfunc IDs under `BPF_PROG_TYPE_UNSPEC`. Violation reporting uses `bpf_prog_find_from_stack()` and BPF stderr stream staging to attach lock addresses, held-lock inventory, and a stack dump to the current BPF program. The irqsave variant also integrates with verifier-recognized irq-flag pointer annotations through `flags__irq_flag`.

## Risks
The ABBA detector is intentionally non-exhaustive and relies on timeout as the final recovery path. The queued path depends on subtle qspinlock bit transitions, MCS node lifetime, and tail cleanup; incorrect ordering would corrupt the queue or strand waiters. NMI nesting beyond available qnodes falls back to unfair trylock behavior and reports `-EDEADLK` on contention. Timeout recovery tears down the whole queue from the head, so regressions can affect fairness and wakeup semantics. The BPF wrappers must always balance preemption and IRQ state on every error path.

## Test and Build Signals
Build coverage needs both `CONFIG_BPF` and qspinlock configurations, plus fallback coverage when `CONFIG_QUEUED_SPINLOCKS` is absent. Runtime signals include successful kfunc registration at late init, lock/unlock pairs preserving preemption and IRQ state, `-EDEADLK` on AA/ABBA patterns, `-ETIMEDOUT` on stuck owners, lock event counter updates, and stderr stream diagnostics containing held-lock state and stack traces.
