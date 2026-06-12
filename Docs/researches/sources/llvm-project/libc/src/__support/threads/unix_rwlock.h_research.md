# Research: sources/llvm-project/libc/src/__support/threads/unix_rwlock.h

## Purpose
Adds Unix ownership checks and deadlock detection around `RawRwLock`.

## Important APIs/Data Structures
`RwLock` stores a `RawRwLock` and an atomic `writer_tid`. It exposes `try_read_lock`, `try_write_lock`, `read_lock`, `write_lock`, `unlock`, and `check_for_destroy`.

## Control Flow
Write acquisition records the current TID on success. Blocking read or write acquisition rejects attempts from the current writer as deadlock. Unlock checks whether the raw lock has an active writer, validates writer ownership, clears `writer_tid`, then delegates to raw unlock.

## Dependencies
Depends on pid types, atomics, common macros, `identifier.h`, and `raw_rwlock.h`.

## Integration Points
Used by pthread rwlock APIs to provide public-facing semantics over the raw packed-state implementation.

## Risks
Only writer ownership is tracked; readers are not owner-tracked. Correct deadlock and permission behavior depends on `internal::gettid()` being reliable across fork and thread lifecycle events.

## Test/Build Signals
Tests should cover writer recursive deadlock, writer-to-reader deadlock, non-owner writer unlock denial, reader unlock behavior, destroy checks, and preference modes inherited from `RawRwLock`.
