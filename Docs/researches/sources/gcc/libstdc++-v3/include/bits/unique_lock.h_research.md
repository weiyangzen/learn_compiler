# Research: sources/gcc/libstdc++-v3/include/bits/unique_lock.h

## Purpose
`unique_lock.h` implements `std::unique_lock`, the movable scoped mutex-ownership wrapper used by `<mutex>` for deferred locking, timed locking, ownership transfer, and RAII-based unlock on scope exit.

## Important APIs/data structures
- `unique_lock<_Mutex>` is the only primary type in the file.
- Internal state is minimal: `mutex_type* _M_device` and `bool _M_owns`.
- Constructor variants cover:
  - immediate locking `unique_lock(mutex_type&)`
  - deferred locking via `defer_lock_t`
  - non-blocking acquisition via `try_to_lock_t`
  - ownership adoption via `adopt_lock_t`
  - timed acquisition via `chrono::time_point` and `chrono::duration`
- Operational methods are `lock`, `try_lock`, `try_lock_until`, `try_lock_for`, `unlock`, `swap`, `release`, `owns_lock`, `operator bool`, and `mutex`.
- Free `swap(unique_lock&, unique_lock&)` forwards to the member `swap`.

## Control flow
- Immediate-lock construction stores the mutex address, calls `lock()`, then marks `_M_owns = true`.
- Deferred and timed constructors only populate the pointer and ownership flag according to the selected acquisition strategy.
- The destructor checks `_M_owns` and calls `unlock()` if the lock is still owned, making release automatic on normal scope exit.
- Move construction transfers both pointer and ownership flag, then nulls and disarms the source object.
- Move assignment uses `unique_lock(std::move(__u)).swap(*this)` to handle self-move safely, matching the in-file defect-resolution note for LWG 4172.
- `lock` and the try-lock functions guard against two invalid states before touching the mutex:
  - null `_M_device` throws `errc::operation_not_permitted`
  - already-owned lock throws `errc::resource_deadlock_would_occur`
- `unlock` throws `operation_not_permitted` if ownership is not held; otherwise it calls the mutex’s `unlock()` and clears `_M_owns`.
- `release` detaches the mutex pointer without unlocking it and clears ownership state, handing raw mutex lifecycle responsibility back to the caller.

## Dependencies
- Internal headers: `bits/chrono.h`, `bits/error_constants.h`, `bits/move.h`, `bits/std_mutex.h`.
- The mutex type parameter must supply the operations used by the chosen constructor/method set: `lock`, `try_lock`, `unlock`, and optionally `try_lock_until` / `try_lock_for`.
- Error handling depends on libstdc++ system-error machinery via `__throw_system_error`.
- Requires C++11 or later.

## Integration points
- The file is an internal implementation header for the public `<mutex>` header.
- `unique_lock` is the ownership type expected by condition variables and other standard synchronization APIs that need lock handoff, deferred locking, or timed waiting.
- Its tag-type constructors integrate with tag objects defined in the mutex support headers (`defer_lock_t`, `try_to_lock_t`, `adopt_lock_t`).

## Risks
- `adopt_lock_t` trusts the caller’s claim that the current thread already owns the mutex; misuse is unchecked beyond a comment.
- `release()` can easily create leaks of lock ownership because the mutex remains locked while RAII cleanup is disabled.
- The class does not encode capabilities statically. Timed constructors and methods assume the mutex type supports timed locking and will fail at compile time otherwise.
- Destructor behavior calls `unlock()` only when `_M_owns` is true, so any state corruption in `_M_owns` would directly affect synchronization correctness.

## Test/build signals
- The file has explicit defect-resolution comments, including the self-move-assignment fix for LWG 4172.
- Many invalid-state paths throw precise `std::errc`-based system errors, which provides observable conformance points for tests.
- There are no local tests or static assertions beyond language-version gating; confidence depends on `<mutex>` and threading conformance tests elsewhere in libstdc++.
