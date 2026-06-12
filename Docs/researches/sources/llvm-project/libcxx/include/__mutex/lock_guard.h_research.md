# Research: sources/llvm-project/libcxx/include/__mutex/lock_guard.h

## Purpose

Implements `std::lock_guard`, the minimal RAII mutex owner that locks on construction and unlocks on destruction.

## Important APIs/data structures

Defines `lock_guard<Mutex>` with `mutex_type`, constructor from `mutex_type&`, constructor from `mutex_type&` plus `adopt_lock_t`, deleted copy operations, and destructor. It also participates in class template argument deduction.

## Control flow

The normal constructor stores the mutex reference and calls `lock()`. The adopt-lock constructor stores the reference without locking, assuming the caller already owns it. The destructor always calls `unlock()`.

## Dependencies

Depends on the lock tag types and libc++ thread-safety annotation macros.

## Integration points

Used throughout libc++ and user code for scope-bound locking, including simple synchronization wrappers where timed or deferred locking is unnecessary.

## Risks

Using `adopt_lock_t` without owning the mutex is caller misuse but produces unlock-on-unowned behavior. The class cannot be moved or released, so it must remain a simple scope guard with no ownership state.

## Test/build signals

Build signals include mutex RAII tests and CTAD tests. Runtime signals are one lock and one unlock call on custom mutex types, plus correct behavior for adopt-lock construction.
