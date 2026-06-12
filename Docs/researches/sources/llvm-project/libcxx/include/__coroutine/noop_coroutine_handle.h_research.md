# Research: sources/llvm-project/libcxx/include/__coroutine/noop_coroutine_handle.h

## Purpose
Defines noop coroutine promise/handle types and the `noop_coroutine()` factory backed by `__builtin_coro_noop` when available.

## Important APIs and Data Structures
- Primary declarations detected here: `noop_coroutine_promise`, `coroutine_handle`, `__noop_coroutine_frame_ty_`, `noop_coroutine_handle`.
- Important callable surface includes `from_address`, `bool`, `done`, `operator`, `resume`, `destroy`, `promise`, `address`, `noop_coroutine`, `noop_coroutine_handle`.
- Configuration macros defined here include `_LIBCPP___COROUTINE_NOOP_COROUTINE_HANDLE_H`.
- The header is 98 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
`noop_coroutine()` returns a typed handle created from the compiler-provided noop coroutine frame when the builtin is available; otherwise this header only declares the types guarded by C++20 support.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config>`, `<__coroutine/coroutine_handle.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`; `__has_builtin(__builtin_coro_noop)`; `defined(_LIBCPP_COMPILER_GCC)`.

## Integration Points
These headers back `<coroutine>` and integrate with compiler coroutine lowering, `std::hash`, comparison operators, and promise-type discovery.

## Risks
Coroutine APIs expose raw frame handles; invalid addresses, promise/frame mismatch, builtin availability, and null-handle operations are the main hazards.

## Test/Build Signals
Build signals require C++20 coroutine support and compiler builtins. Tests should compile coroutine functions, verify handle conversions/comparisons/hash, and exercise noop/trivial awaitable behavior.
