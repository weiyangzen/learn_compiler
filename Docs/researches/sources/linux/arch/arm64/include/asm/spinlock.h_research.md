# Research: sources/linux/arch/arm64/include/asm/spinlock.h

## Purpose
This header wires arm64 queued spinlock/read-write lock support into the generic locking layer and defines a couple of arm64-specific lock semantics.

## Important APIs/data structures
It includes `asm/qspinlock.h` and `asm/qrwlock.h`, defines `smp_mb__after_spinlock()` as `smp_mb()`, and exports `vcpu_is_preempted(int cpu)` as an inline always returning false.

## Control flow
There is no meaningful runtime branching. The `vcpu_is_preempted()` stub is intentionally constant because arm64 does not provide paravirtualized preemption feedback through this path.

## Dependencies
It depends on the qspinlock/qrwlock arm64 implementations and the generic spinlock API expectations.

## Integration points
Generic spinlock code uses `smp_mb__after_spinlock()`, and optimistic spinning infrastructure may call `vcpu_is_preempted()`. The comment warns that changing the behavior would affect `osq_lock()` assumptions.

## Risks
Although tiny, this header sits in the core locking path. Weakening the memory barrier or changing `vcpu_is_preempted()` semantics carelessly could introduce subtle locking regressions.

## Test/build signals
Validation comes from lock correctness and performance across SMP workloads. There are no internal assertions, so regressions appear under contention or memory-ordering stress.
