# Research: sources/llvm-project/libcxx/include/__cxx03/__mutex/unique_lock.h

## Purpose
Implements `std::unique_lock`, a movable lock wrapper with deferred, try, timed, adopt, unlock, release, and ownership-query operations.

## Important APIs/Data Structures
`unique_lock<Mutex>` exposes constructors for immediate/deferred/try/adopt locking, timed constructors when mutex supports them, move constructor/assignment, destructor, `lock`, `try_lock`, `try_lock_for`, `try_lock_until`, `unlock`, `swap`, `release`, `mutex`, and `owns_lock`.

## Control Flow
The object stores a mutex pointer and a boolean ownership flag. Constructors set the pointer and optionally acquire ownership. Member lock functions validate state, call the underlying mutex operation, and update ownership. Destruction unlocks only when ownership is true; `release` returns the pointer and clears ownership without unlocking.

## Dependencies
Depends on mutex tag types, system error support, swap/move utilities, chrono for timed operations, and lockable mutex APIs.

## Integration Points
Used by condition variables and user code that needs movable lock ownership or lock state manipulation beyond `lock_guard`.

## Risks
State validation must throw or report errors for locking twice, unlocking when not owning, or using a null mutex. `release` intentionally leaks responsibility to the caller, so misuse can leave locks held.

## Test/Build Signals
Build signals are instantiation with basic and timed mutex types. Test signals include all tag constructors, move transfer, release semantics, double-lock/unlock error behavior, timed lock forwarding, swap, and destructor unlock.
