# Research: sources/gcc/libstdc++-v3/src/c++20/atomic.cc

## Purpose
Implements libstdc++ support for C++20 atomic wait/notify operations, including platform-specific blocking primitives, proxy waits for unsupported object sizes, spinning heuristics, and timed waits.

## Important APIs/Data Structures
- Platform hooks: `__platform_wait`, `__platform_notify`, `__platform_wait_until`, `__platform_load`.
- Core state type: `__waitable_state` with waiter count, optional mutex/condvar, and proxy version counter.
- RAII helpers: `scoped_wait`, `waiter_lock`.
- Algorithms: `__spin_impl`, `__wait_impl`, `__notify_impl`, `__wait_until_impl`.
- `__wait_args::_M_setup_proxy_wait` establishes proxy waiting on `_M_ver`.

## Control Flow
Compile-time selection picks Linux futex, Apple `__ulock_*`, FreeBSD `_umtx_op`, or a mutex/condvar fallback. Wait operations may spin briefly first, then either wait directly on the atomic object or on a proxy version counter chosen by `use_proxy_wait`. Notify operations either wake platform waiters directly or increment the proxy version and wake all shared proxy waiters. Timed waits mirror the same structure with timeout handling.

## Dependencies
- Gated by `__glibcxx_atomic_wait`.
- Includes `<atomic>`, `<bits/atomic_timed_wait.h>`, mutex/condvar internals, hashing support, and platform system headers.
- Uses `__wait_args_base`, `__wait_flags`, `__wait_result_type`, and chrono timeout helpers defined elsewhere in libstdc++.

## Integration Points
This file backs the runtime behavior of `std::atomic::wait`, `notify_one`, and `notify_all` style facilities. It is a low-level runtime component shared across atomic specializations and must preserve ABI and blocking semantics.

## Risks
- Proxy waiting hashes multiple addresses into a small static wait-state table, so correctness depends on careful versioning and wake-all behavior.
- Platform-specific syscalls have subtly different wake and timeout semantics.
- Contention tracking and proxy/direct wait mode must stay consistent between setup, wait, and notify.

## Test/Build Signals
- Entire file is compiled only when `__glibcxx_atomic_wait` is enabled.
- `_GLIBCXX_HAVE_PLATFORM_WAIT`, `_GLIBCXX_HAVE_LINUX_FUTEX`, Apple version checks, and FreeBSD checks choose the backend.
- The Makefiles include this file in the C++20 convenience library unconditionally for hosted builds.
