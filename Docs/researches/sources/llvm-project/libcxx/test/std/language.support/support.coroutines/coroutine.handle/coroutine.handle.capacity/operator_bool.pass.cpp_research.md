# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/coroutine.handle/coroutine.handle.capacity/operator_bool.pass.cpp

## Purpose
This file provides coverage for `coroutine_handle::operator bool`. The helper checks explicit, noexcept conversion from null and non-null handles for both `coroutine_handle<>` and typed handles.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, local `coroutine_handle`, local `Promise`, local `C`.
The declared include surface is `<coroutine>`, `<type_traits>`, `<cassert>`, `"test_macros.h"`.

## Control Flow
The test is organized around `do_test`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `static_assert(std::is_nothrow_constructible<bool, C>::value, "");`; `static_assert(!std::is_convertible<C, bool>::value, "");`; `static_assert(bool(c) == false, "");`; `ASSERT_NOEXCEPT(bool(c));`.

## Dependencies
standard headers `<coroutine>`, `<type_traits>`, `<cassert>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 10 checked lines, including `static_assert(std::is_nothrow_constructible<bool, C>::value, "");` and `static_assert(!std::is_convertible<C, bool>::value, "");`
