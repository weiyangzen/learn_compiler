# Research: sources/linux/lib/dec_and_lock.c

## Purpose
This file implements helpers that decrement an atomic reference count and acquire a lock if the decrement reaches zero. The helpers preserve atomicity between the final decrement and lock acquisition.

## Important APIs/Data Structures
The exported APIs are `atomic_dec_and_lock()`, `_atomic_dec_and_lock_irqsave()`, `atomic_dec_and_raw_lock()`, and `_atomic_dec_and_raw_lock_irqsave()`. They operate on `atomic_t` counters and either `spinlock_t` or `raw_spinlock_t`; the irqsave variants return interrupt flags through an `unsigned long *`.

## Control Flow
Each helper first tries `atomic_add_unless(atomic, -1, 1)` to perform the common non-final decrement without taking the lock. If the count was 1, it takes the supplied lock, performs `atomic_dec_and_test()`, and returns 1 while leaving the lock held when the count reaches zero. If another thread changed the count, it releases the lock and returns 0.

## Dependencies
The file depends on Linux atomic operations, spinlock/raw spinlock APIs, and symbol export support.

## Integration Points
Reference-counted kernel objects use these helpers in release paths where the final owner must run teardown while holding a protecting lock. The raw-lock variants support lower-level users that cannot use regular spinlocks.

## Risks
Callers must understand that a return value of 1 transfers a held lock to the caller, which must unlock it. Replacing this with a separate decrement and lock would introduce a race. The irqsave variants only set meaningful flags when the lock is actually taken.

## Test/Build Signals
Build signals cover atomic and lock API compatibility. Runtime tests should stress concurrent decrements from multiple CPUs and verify exactly one final-release path observes success with the lock held.
