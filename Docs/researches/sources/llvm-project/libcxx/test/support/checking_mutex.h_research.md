# Research: sources/llvm-project/libcxx/test/support/checking_mutex.h

## Purpose
Defines a small mutex-like test double that records which locking API was used and asserts correct lock/unlock sequencing.

## Important APIs/data structures
`checking_mutex::state` enumerates `locked_via_lock`, `locked_via_try_lock`, `locked_via_try_lock_for`, `locked_via_try_lock_until`, `unlocked`, and `none`. The object stores `current_state`, `last_try`, and `reject`. It implements `lock`, `unlock`, `try_lock`, timed try-lock overloads, and deletes `operator&` plus comma use.

## Control flow
`lock` asserts that the mutex is unlocked and not rejecting, then marks it locked and enables rejection for subsequent tries. Try-lock methods set `last_try`, fail if `reject` is true, and otherwise enter the corresponding locked state. `unlock` resets the state and clears rejection. The destructor asserts that the mutex is not destroyed while locked.

## Dependencies
Uses `<cassert>` and `<chrono>`.

## Integration points
Used by lock adaptor, scoped lock, and timed lock tests that need to observe which mutex operation a library algorithm selected.

## Risks
This is not a real synchronization primitive and has no thread-safety guarantees. Tests must not use it concurrently except as a deterministic single-threaded probe.

## Test/build signals
Assertions expose incorrect double-locking, missing unlocks, destructor-with-lock bugs, and unexpected selection of lock APIs through `last_try`.
