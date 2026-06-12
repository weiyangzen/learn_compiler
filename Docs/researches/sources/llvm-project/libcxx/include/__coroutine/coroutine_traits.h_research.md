# Research: sources/llvm-project/libcxx/include/__coroutine/coroutine_traits.h

## Purpose
Defines `coroutine_traits` and SFINAE support for finding a coroutine return type's nested `promise_type`.

## Important APIs and Data Structures
- Primary declarations detected here: `_Tp`, `__coroutine_traits_sfinae`, `_Ret`, `coroutine_traits`, `promise_type`.
- Configuration macros defined here include `_LIBCPP___COROUTINE_COROUTINE_TRAITS_H`.
- The header is 49 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
Runtime behavior is a thin standard wrapper over compiler coroutine intrinsics, while most type selection happens at compile time through templates and traits.

## Dependencies
- Direct listed/unlisted header dependencies are `<__config>`, `<__type_traits/void_t.h>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
Compiler coroutine lowering looks for `std::coroutine_traits<R, Args...>::promise_type`; promise type selection therefore depends on this header.

## Risks
Coroutine APIs expose raw frame handles; invalid addresses, promise/frame mismatch, builtin availability, and null-handle operations are the main hazards.

## Test/Build Signals
Build signals require C++20 coroutine support and compiler builtins. Tests should compile coroutine functions, verify handle conversions/comparisons/hash, and exercise noop/trivial awaitable behavior.
