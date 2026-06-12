# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/coroutine.traits/promise_type.pass.cpp

## Purpose
This file provides coverage for `std::coroutine_traits<...>::promise_type` deduction. The file defines return types with promise_type and validates that coroutine traits pick the correct promise across argument lists and member qualifiers.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_traits`, local `A`, local `B`, local `C`, local `D`, local `E`, local `std`, local `T`, local `Expect`, local `promise_type`, local `Traits`.
The declared include surface is `<coroutine>`, `<type_traits>`, `"test_macros.h"`.

## Control Flow
The test is organized around `has_promise_type`, `has_promise_type`, `has_promise_type`, `check_type`, `check_no_type`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `static_assert(has_promise_type<Traits>(), "");`; `static_assert(std::is_same<typename Traits::promise_type, Expect>::value, "");`; `static_assert(!has_promise_type<Traits>(), "");`.

## Dependencies
standard headers `<coroutine>`, `<type_traits>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 3 checked lines, including `static_assert(has_promise_type<Traits>(), "");` and `static_assert(std::is_same<typename Traits::promise_type, Expect>::value, "");`
