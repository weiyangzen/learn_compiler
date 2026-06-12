# Research: sources/llvm-project/libcxx/include/__coroutine/trivial_awaitables.h

## Purpose
Defines `suspend_never` and `suspend_always`, the trivial awaitable types used by coroutine promise hooks.

## Important APIs and Data Structures
- Primary declarations detected here: `suspend_never`, `suspend_always`.
- Important callable surface includes `await_ready`, `await_suspend`, `await_resume`.
- The header is 41 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
Runtime behavior is a thin standard wrapper over compiler coroutine intrinsics, while most type selection happens at compile time through templates and traits.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config>`, `<__coroutine/coroutine_handle.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers back `<coroutine>` and integrate with compiler coroutine lowering, `std::hash`, comparison operators, and promise-type discovery.

## Risks
Coroutine APIs expose raw frame handles; invalid addresses, promise/frame mismatch, builtin availability, and null-handle operations are the main hazards.

## Test/Build Signals
Build signals require C++20 coroutine support and compiler builtins. Tests should compile coroutine functions, verify handle conversions/comparisons/hash, and exercise noop/trivial awaitable behavior.
