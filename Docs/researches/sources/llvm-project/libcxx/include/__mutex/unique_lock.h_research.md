# Research: sources/llvm-project/libcxx/include/__mutex/unique_lock.h

## Purpose

Implements `std::unique_lock`, the movable RAII lock owner that supports deferred locking, try-locking, timed locking, release, and manual lock state transitions.

## Important APIs/data structures

Defines `unique_lock<Mutex>` with constructors for default, lock-now, `defer_lock_t`, `try_to_lock_t`, `adopt_lock_t`, timed duration/time-point locking, destructor, move operations, `lock`, `try_lock`, `try_lock_for`, `try_lock_until`, `unlock`, `swap`, `release`, `owns_lock`, conversion to bool, and `mutex`. It also provides non-member `swap` and CTAD support.

## Control flow

The object stores a mutex pointer and an owns flag. Locking operations validate that a mutex exists and the lock is not already owned, then call the corresponding mutex method and update ownership. Unlock validates ownership before calling `unlock`. Destruction unlocks only when the owns flag is true. Move transfers pointer and ownership and clears the source.

## Dependencies

Depends on chrono for timed constructors, system error throwing helpers, lock tag types, swap, and libc++ thread-safety annotations.

## Integration points

Used by condition variables, PMR synchronized resources, and user code that needs movable or conditional lock ownership rather than strict lexical locking.

## Risks

State validation must throw `system_error` with correct error codes for null, double-lock, and unlock-without-lock cases. Move and release must not accidentally unlock twice or leave stale ownership. Timed locking requires mutex types with matching timed APIs.

## Test/build signals

Build signals include unique-lock conformance tests for custom mutex, timed mutex, CTAD, and move-only behavior. Runtime signals include error-path exceptions, release preventing destructor unlock, timed try-lock results, and lock/unlock call counts.
