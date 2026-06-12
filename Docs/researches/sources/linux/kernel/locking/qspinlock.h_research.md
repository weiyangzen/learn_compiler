# Research: sources/linux/kernel/locking/qspinlock.h

## Purpose
Defines shared queued spinlock constants, qnode layout, tail encoding helpers, and low-level lock-word operations used by native and paravirtualized qspinlock slow paths.

## Important APIs/Data Structures
- `_Q_MAX_NODES` is 4, matching task, softirq, hardirq, and NMI nesting assumptions.
- `_Q_PENDING_LOOPS` bounds pending-bit spinning.
- `struct qnode` wraps `struct mcs_spinlock` and reserves extra words for paravirt state when needed.
- `encode_tail()` and `decode_tail()` compress CPU and nesting index into the qspinlock tail field.
- `clear_pending()`, `clear_pending_set_locked()`, `xchg_tail()`, `queued_fetch_set_pending_acquire()`, and `set_locked()` abstract lock-word manipulation.

## Control Flow
- Slow paths use `encode_tail()` before publishing their qnode as the new tail.
- `xchg_tail()` either updates a byte/halfword tail field or cmpxchg-updates the full lock word depending on `_Q_PENDING_BITS`.
- Pending-bit helpers support the optimistic pending-to-locked transition before full MCS queueing.
- `set_locked()` writes the lock byte when queue head ownership is established.

## Dependencies
- Depends on asm-generic qspinlock and MCS spinlock layouts, percpu helpers, and atomic operations supplied by architecture headers.
- Conditional code depends on `_Q_PENDING_BITS` and lock-word field layout from architecture/generic qspinlock definitions.

## Integration Points
- Included by `qspinlock.c` and reused in the generated paravirt slow path.
- Architecture qspinlock code can override `queued_fetch_set_pending_acquire()`.
- Paravirt qspinlock uses the larger `struct qnode` storage to fit `struct pv_node`.

## Risks
- Tail encoding assumes CPU count fits `_Q_TAIL_CPU_BITS`; exceeding that is caught by build checks in the C file.
- Small atomic field operations must match architecture support for byte/halfword atomicity.
- Any layout change must preserve `struct pv_node` fitting inside `struct qnode`.
- Relaxed `xchg_tail()` semantics depend on callers initializing nodes and issuing barriers first.

## Test/Build Signals
- Build with different qspinlock field layouts and paravirt options.
- Compile-time assertions catch CPU-bit and node-size mismatches.
- Runtime contention tests validate tail decode/linking and pending-bit transitions.
