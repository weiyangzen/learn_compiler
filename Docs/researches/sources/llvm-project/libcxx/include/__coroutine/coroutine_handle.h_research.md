# Research: sources/llvm-project/libcxx/include/__coroutine/coroutine_handle.h

## Purpose
Implements `std::coroutine_handle`, including the primary void handle, promise-specialized handle, address conversion, resume/destroy/done operations, comparisons, and hashing.

## Important APIs and Data Structures
- Primary declarations detected here: `_Promise`, `coroutine_handle`, `_Tp`, `hash`, `_RawPromise`, `=`, `==`, `<=>`.
- Important callable surface includes `coroutine_handle`, `address`, `from_address`, `bool`, `done`, `_LIBCPP_ASSERT_VALID_EXTERNAL_API_CALL`, `operator`, `resume`, `destroy`, `compare_three_way`.
- Configuration macros defined here include `_LIBCPP___COROUTINE_COROUTINE_HANDLE_H`.
- The header is 178 lines and is protected by its libc++ internal include guard plus system-header pragma handling.

## Control Flow
Operations are thin wrappers over compiler coroutine builtins: `resume` calls `__builtin_coro_resume`, `destroy` calls `__builtin_coro_destroy`, `done` calls `__builtin_coro_done`, and promise access maps frame storage back to the promise object.

## Dependencies
- Direct listed/unlisted header dependencies are `<__assert>`, `<__config>`, `<__cstddef/nullptr_t.h>`, `<__cstddef/size_t.h>`, `<__functional/hash.h>`, `<__memory/addressof.h>`, `<__type_traits/remove_cv.h>`, `<compare>`.
- Notable gates are `!defined(_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER)`; `_LIBCPP_STD_VER >= 20`.

## Integration Points
These headers back `<coroutine>` and integrate with compiler coroutine lowering, `std::hash`, comparison operators, and promise-type discovery.

## Risks
Coroutine handles are raw frame pointers. Null, completed, or mismatched promise handles can become undefined behavior if assertions or conversions are weakened.

## Test/Build Signals
Build signals require C++20 coroutine support and compiler builtins. Tests should compile coroutine functions, verify handle conversions/comparisons/hash, and exercise noop/trivial awaitable behavior.
