# Research: sources/gcc/libstdc++-v3/src/c++11/thread.cc

## Purpose
Provides the out-of-line runtime implementation for `std::thread` and part of `std::this_thread` in libstdc++. The file handles native thread startup, join/detach behavior, hardware concurrency detection, and the library sleep primitive used behind `sleep_for`-style functionality.

## Important APIs/Data Structures
- `execute_native_thread_routine(void*)`: C-linkage trampoline that takes ownership of a `thread::_State` object and invokes `_M_run()`.
- `execute_native_thread_routine_compat(void*)`: ABI-compat trampoline for the older shared-state thread representation enabled by `_GLIBCXX_THREAD_ABI_COMPAT`.
- `thread::_State::~_State()`: virtual base cleanup point for thread state objects produced by templated thread constructors.
- `thread::join()`, `thread::detach()`, `thread::_M_start_thread(...)`, and `thread::hardware_concurrency()`.
- `this_thread::__sleep_for(chrono::seconds, chrono::nanoseconds)`: central sleep helper selected by platform macros.
- `_GLIBCXX_NPROCS`: macro-defined abstraction over several host-specific CPU-count APIs.

## Control Flow
- If `_GLIBCXX_HAS_GTHREADS` is enabled, `thread::_M_start_thread` first forces retention of the `depend` symbol for LTO purposes, checks `__gthread_active_p()`, and then calls `__gthread_create` with the appropriate trampoline.
- The normal trampoline reconstructs `_State_ptr` ownership from the raw pointer and runs `_M_run()`. The compatibility trampoline breaks the intentionally created reference cycle in the legacy shared-state representation before running.
- `join()` and `detach()` validate that the thread has a non-default ID, call the corresponding `__gthread_*` primitive, throw `system_error` on failure, and clear `_M_id` on success.
- `hardware_concurrency()` reads the configured CPU-count source and clamps negative results to zero.
- `__sleep_for` selects one of three strategies:
  - `nanosleep` loop with EINTR retry.
  - `sleep`/`usleep` composition with steady-clock deadline recomputation when only coarser APIs exist.
  - Win32 `Sleep` with overflow-aware chunking into `DWORD`-sized sleeps.

## Dependencies
- Standard headers: `<memory>`, `<thread>`, `<system_error>`, `<cerrno>`.
- Libstdc++ internals: `<cxxabi_forced.h>`, `<bits/functexcept.h>`, gthread abstractions from `<thread>` and configured headers.
- Platform APIs: `pthread`-style gthread backends, `get_nprocs`, `sysctl`, `sysconf`, `sleep`, `usleep`, `nanosleep`, or Win32 `GetSystemInfo` / `Sleep`.

## Integration Points
- This file is the implementation target for the inline `std::thread` API exposed in headers.
- It depends on the libstdc++ gthread abstraction layer, so the same source integrates with pthread, Win32, or other backend thread providers selected at configure time.
- `std::system_error` from `<system_error>` is the observable error surface for failed joins, detaches, and thread creation.

## Risks
- Behavior changes materially with configuration macros; unsupported or partially configured targets can fail at compile time via the explicit `#error` for missing sleep support.
- The ABI-compat path is delicate because it intentionally creates and later breaks a reference cycle around legacy thread state ownership.
- Sleep behavior can vary in granularity and signal handling across platforms, so timing-sensitive regressions may be backend-specific.

## Test/Build Signals
- Major code paths are gated by `_GLIBCXX_HAS_GTHREADS`, `_GLIBCXX_THREAD_ABI_COMPAT`, `_GLIBCXX_USE_NANOSLEEP`, `_GLIBCXX_HAVE_SLEEP`, `_GLIBCXX_USE_WIN32_SLEEP`, and CPU-detection macros.
- Thread creation, join/detach, and `hardware_concurrency()` tests indirectly validate the gthread path selection here.
- Sleep-related tests must tolerate backend timing differences because the implementation intentionally degrades to coarser APIs on some targets.
