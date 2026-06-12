# Research: sources/llvm-project/libcxx/include/__stop_token/atomic_unique_lock.h

## Purpose
Implements `__atomic_unique_lock`, an RAII lock built on a bit inside an atomic state word rather than a mutex.

## Important APIs/Data Structures
`__atomic_unique_lock<_State, _LockedBit>` stores a reference to `std::atomic<_State>` and a lock-owned flag. `_LockedBit` must have exactly one bit set. Constructors can lock unconditionally or attempt locking with a give-up predicate and custom state transformation.

## Control Flow
Locking loads the state, waits while the lock bit is set, optionally gives up, then CASes in the locked state. Unlocking clears the lock bit with release ordering and calls `notify_all`. Destruction unlocks if owned.

## Dependencies
Uses `<atomic>`, `std::has_single_bit`, atomic wait/notify, and memory-order constants.

## Integration Points
`__stop_state` uses this type to guard its intrusive callback list while packing the lock bit into the same atomic state as stop-request and stop-source-counter bits.

## Risks
Memory ordering is subtle: acquire is needed for list reads after locking, release for writes before unlocking, and acq_rel for stop requests that set other bits. Predicates and state transforms must not violate the single lock-bit protocol.

## Test/Build Signals
Available for C++20 and later. Threaded tests should cover contended lock/unlock, give-up predicates, custom state transition, destructor unlock, notify wakeups, and static assertion for invalid lock bits.
