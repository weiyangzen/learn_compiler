# Research: sources/llvm-project/libcxx/include/__cxx03/__mutex/lock_guard.h

## Purpose
Implements the simple RAII mutex wrapper `std::lock_guard` for C++03 libc++.

## Important APIs/Data Structures
`lock_guard<Mutex>` has a constructor that locks the mutex, an adopting constructor taking `adopt_lock_t`, and a destructor that unlocks. Copying is disabled.

## Control Flow
The normal constructor stores a mutex reference and calls `lock()`. The adopt constructor stores the reference without locking because the caller already owns the lock. Destruction always calls `unlock()` on the referenced mutex.

## Dependencies
Depends on `__config` and mutex tag types; the mutex type must provide `lock` and `unlock` members.

## Integration Points
Used by library code and users for scope-bound locking and by internal synchronization paths where a non-movable guard is sufficient.

## Risks
Using `adopt_lock_t` without actually owning the mutex causes undefined behavior on destruction. Since it stores a reference, the mutex must outlive the guard.

## Test/Build Signals
Build signals are instantiation with `mutex`, `recursive_mutex`, and custom lockable types. Test signals include lock/unlock pairing, exception-safe unlock on scope exit, non-copyability, and adopt-lock behavior.
