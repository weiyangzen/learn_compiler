# Research: sources/linux/include/linux/osq_lock.h

## Purpose
Declares the optimistic spinning queue lock used to serialize mutex/rwsem optimistic spinners with compact per-CPU queue state.

## Important APIs/data structures
`struct optimistic_spin_queue` contains an atomic tail. APIs/macros are `OSQ_LOCK_UNLOCKED`, `osq_lock_init`, `osq_lock`, `osq_unlock`, and `osq_is_locked`.

## Control flow
A contender attempts to enqueue in the OSQ and spin while ownership can plausibly transfer quickly; unlock advances or clears the queue tail. `osq_is_locked` tests whether the tail differs from the unlocked value.

## Dependencies
Depends on atomic operations and scheduler/locking implementation details in the corresponding source file.

## Integration points
Integrates with mutex and rwsem optimistic spinning to reduce sleeping/wakeup overhead under short hold times.

## Risks
Correctness depends on strict queue ownership and CPU node handling in the implementation. It is not a general-purpose spinlock replacement for arbitrary critical sections.

## Test/build signals
Build signals are lock primitives compiling under SMP configs. Runtime signals include reduced contention latency and no deadlocks in mutex/rwsem optimistic spinning tests.
