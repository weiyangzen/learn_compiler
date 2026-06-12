# Research: sources/linux/include/linux/bit_spinlock.h

## Purpose
This header implements spinlock-like synchronization using a single bit inside an existing unsigned long word, for space-constrained kernel structures that cannot carry a full `spinlock_t`.

## Important APIs/Data Structures
The key APIs are `bit_spin_lock()`, `bit_spin_trylock()`, `bit_spin_unlock()`, `__bit_spin_unlock()`, and `bit_spin_is_locked()`. The `__bitlock()` context helper creates lockdep/static-analysis tokens for each bit/address pair.

## Control Flow
Lock acquisition disables preemption, tries `test_and_set_bit_lock()`, and busy-waits with `cpu_relax()` while contested. Trylock returns immediately on contention. Unlock clears the bit with lock-release semantics and reenables preemption.

## Dependencies
It depends on kernel atomics, preemption control, bug/check helpers, architecture `cpu_relax()`, and SMP/debug-spinlock configuration branches.

## Integration Points
Low-level memory and filesystem structures may use bit spinlocks when embedding a normal lock would be too expensive.

## Risks
Risks include higher overhead than normal spinlocks, forgetting preemption semantics, using non-atomic bit operations, deadlocks from nested bit locks, and false sharing on heavily contended words.

## Test/Build Signals
Build signals include SMP and UP/debug configurations. Runtime signals include lockdep/static-analysis cleanliness, no preemption imbalance, and stress tests with contended bit locks.
