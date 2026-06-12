# Research: sources/linux/kernel/locking/mcs_spinlock.h

## Purpose

`mcs_spinlock.h` defines the generic Mellor-Crummey and Scott queue spinlock helpers. An MCS lock gives fair FIFO acquisition while each waiter spins on its own node, reducing cacheline bouncing compared with simple test-and-set locks.

## Important APIs and data structures

- `mcs_spin_lock(struct mcs_spinlock **lock, struct mcs_spinlock *node)` enqueues a caller-owned node and waits until the predecessor passes ownership.
- `mcs_spin_unlock(struct mcs_spinlock **lock, struct mcs_spinlock *node)` releases the lock or hands it to the next queued node.
- `struct mcs_spinlock` is provided by `<asm/mcs_spinlock.h>` and contains at least `locked` and `next` fields used here.
- `arch_mcs_spin_lock_contended()` defaults to `smp_cond_load_acquire()` but can be overridden by the architecture.
- `arch_mcs_spin_unlock_contended()` defaults to `smp_store_release()` but can be overridden by the architecture.

## Control flow

The lock path initializes the node, atomically exchanges it into the lock tail, and returns immediately if there was no predecessor. If a predecessor exists, it stores itself into `prev->next` and waits on `node->locked` until the predecessor releases. The unlock path first reads `node->next`; if no successor is visible, it tries to release the tail with `cmpxchg_release(lock, node, NULL)`. If that fails, a successor is concurrently linking itself, so unlock waits for `node->next` to appear and then sets the successor's `locked` flag.

## Dependencies

The header depends on architecture MCS definitions and atomic/memory-ordering primitives such as `xchg`, `cmpxchg_release`, `READ_ONCE`, `WRITE_ONCE`, `smp_cond_load_acquire`, `smp_store_release`, and `cpu_relax`. Correctness relies on acquire/release ordering and the full barrier semantics of `xchg()`.

## Integration points

This is a low-level helper for queueing spinlock implementations and optimistic spinning paths that need a fair local-spinning queue. Callers must allocate one node per acquisition attempt, usually on the stack or per-CPU state, and must pass the same node to unlock.

## Risks

The caller-owned node must remain valid from enqueue through unlock; reusing or freeing it early corrupts the queue. The acquire/release pair is not a full inter-CPU barrier on every architecture, and the header explicitly tells callers that need that property to use `smp_mb__after_unlock_lock()` after locking. Architecture overrides must preserve the required semantics. Unlock has a delicate race with a successor linking `prev->next`; removing the wait would lose wakeups.

## Test/build signals

Build coverage requires architecture support for `struct mcs_spinlock` and the atomic primitives. Runtime signals are indirect through users such as qspinlock or optimistic spinning tests: fairness under contention, no stuck waiters, and correct lock handoff under high CPU concurrency. Memory-ordering bugs would usually surface as rare data races or hangs under stress testing.
