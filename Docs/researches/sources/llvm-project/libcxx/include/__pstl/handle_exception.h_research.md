# Research: sources/llvm-project/libcxx/include/__pstl/handle_exception.h

## Purpose
Provides the front-end PSTL wrapper that converts backend `optional` results into user-visible results or `bad_alloc`.

## Important APIs/Data Structures
Defines `__handle_exception_impl<_BackendFunction>` as a `noexcept` backend call wrapper and `__handle_exception<_BackendFunction>` as the public internal unwrapping helper.

## Control Flow
`__handle_exception` forwards arguments to the `noexcept` helper, receives an `optional`, throws `std::__throw_bad_alloc()` on `nullopt`, and otherwise moves out the contained result.

## Dependencies
Depends on `<optional>`, `__new/exceptions.h`, forward/move utilities, `__config`, and C++17 mode.

## Integration Points
Used by PSTL frontend algorithms after dispatch chooses a backend function. It enforces the backend contract documented in `backend_fwd.h` and `cpu_traits.h`.

## Risks
The helper must not evaluate user code that can throw before entering the `noexcept` backend call; otherwise parallel-policy exception semantics could be violated. All infrastructure failures are collapsed to `bad_alloc`.

## Test/Build Signals
Tests should cover successful result extraction, `nullopt` to `bad_alloc`, move-only results, and exception-policy behavior for user predicates handled outside this helper.
