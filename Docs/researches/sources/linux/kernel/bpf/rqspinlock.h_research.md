# Research: sources/linux/kernel/bpf/rqspinlock.h

## Purpose
This header provides the local queued-spinlock tail compare-and-swap helper needed by the resilient spinlock slow path. It exists to update only the queue tail portion of a qspinlock word while preserving the current locked and pending bits.

## Important APIs and Data Structures
`try_cmpxchg_tail(struct qspinlock *lock, u32 tail, u32 new_tail)` is the only API defined here. It reads `lock->val`, validates that `_Q_TAIL_MASK` still matches the expected tail, composes a new word from the current `_Q_LOCKED_PENDING_MASK` bits plus `new_tail`, and applies `atomic_try_cmpxchg_relaxed()`.

## Control Flow
The helper loops over atomic compare-exchange retries. If the observed tail has already changed, it returns `false` immediately. If the locked or pending bits changed but the tail remains the expected value, it recomputes the desired word and retries until the relaxed cmpxchg succeeds, then returns `true`.

## Dependencies
The header includes `../locking/qspinlock.h` for `struct qspinlock` and qspinlock bit masks. It depends on Linux atomic APIs and the qspinlock word layout, but deliberately avoids 16-bit cmpxchg because that operation is not universally available.

## Integration Points
`rqspinlock.c` uses this helper when a timed-out queue head tries to reset the qspinlock tail to zero. The helper preserves lock and pending state so timeout cleanup can coexist with concurrent owner or pending-bit transitions.

## Risks
The helper assumes the qspinlock bit layout from the included internal header. Relaxed ordering is intentional and relies on the slow path's publication barriers, so moving this helper or reusing it outside that protocol would be risky. Returning `false` on stale tail drives successor wakeup logic in the caller; misinterpreting that return would leave queue nodes waiting.

## Test and Build Signals
Build signals are compile-time use of qspinlock internals and atomic cmpxchg availability. Runtime signals come indirectly from resilient queued spinlock timeout tests: final waiter cleanup should clear the tail, while non-final waiter cleanup should fail the tail cmpxchg and hand timeout state to the next node.
