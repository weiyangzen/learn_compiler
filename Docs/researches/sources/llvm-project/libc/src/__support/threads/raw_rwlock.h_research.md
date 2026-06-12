# Research: sources/llvm-project/libc/src/__support/threads/raw_rwlock.h

## Purpose
Implements a futex-backed reader-writer lock core with configurable reader or writer preference and optional process-shared futex waits.

## Important APIs/Data Structures
`rwlock::LockResult` maps lock outcomes to errno-like values. `WaitingQueue` tracks pending readers/writers and separate serialization futexes. `RwState` packs pending-reader bit, pending-writer bit, active-reader count, and active-writer bit into one atomic integer. `RawRwLock` provides try/read/write lock and unlock operations.

## Control Flow
Fast paths CAS the packed state for reader count increments or writer-bit acquisition. Slow paths optionally convert timeouts, spin until lock availability or pending contention, register as pending in the waiting queue, wait on the role-specific serialization futex, unregister, then retry acquisition. Unlock clears writer state or decrements reader count; the last active owner with pending waiters notifies either writers or readers.

## Dependencies
Depends on atomics, limits, optional/error wrappers, assertions, raw mutex, sleep hints, errno macros, and optional timeout monotonicity conversion.

## Integration Points
Wrapped by `unix_rwlock.h`, which adds writer ownership tracking and deadlock/permission checks. Used by pthread rwlock implementations.

## Risks
Packed-state overflow, fairness under preference choices, timeout imprecision while acquiring the waiting queue, and notification ordering are the main risks. Raw unlock cannot identify owning threads.

## Test/Build Signals
Tests should cover multiple readers, exclusive writers, try-lock busy cases, reader-count overflow, timeout, writer-preference blocking of new readers, shared mode, and unlock permission behavior through the Unix wrapper.
