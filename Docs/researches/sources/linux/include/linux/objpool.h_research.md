# Research: sources/linux/include/linux/objpool.h

## Purpose
Implements the public interface and hot inline operations for a fixed-capacity, preallocated, per-CPU ring-array object pool intended for allocation contexts where normal allocation is too expensive or forbidden.

## Important APIs/data structures
`struct objpool_slot` stores per-CPU ring `head`, `tail`, `last`, mask, and entries. `struct objpool_head` stores sizing, GFP flags, refcount, CPU slot array, release callback, and context. APIs include `objpool_init`, `objpool_pop`, `objpool_push`, `objpool_drop`, `objpool_free`, and `objpool_fini`.

## Control flow
Initialization preallocates zeroed objects and distributes them to CPU slots. `objpool_pop` disables local IRQs, scans possible CPUs from the current CPU, and atomically consumes a ready entry. `objpool_push` disables local IRQs, reserves a tail slot on the current CPU, writes the object pointer, and publishes it with release ordering. Drop/fini/free handle teardown and outstanding users.

## Dependencies
Depends on atomic/refcount primitives, cpumasks, IRQ flag helpers, SMP helpers, READ/WRITE_ONCE, and memory barriers.

## Integration points
Integrates with users such as probe or tracing subsystems that need fast object reuse in IRQ/thread contexts without per-operation allocation.

## Risks
Capacity is fixed, objects must not be pushed twice or after the wrong lifetime transition, and the lockless ring relies on the acquire/release ordering around `head`, `tail`, `last`, and entries.

## Test/build signals
Build signals are inline compile coverage under SMP and non-SMP configs. Runtime signals are no NULL pops under expected capacity, no WARN_ON_ONCE full-ring faults, and correct teardown behavior when outstanding objects are dropped later.
