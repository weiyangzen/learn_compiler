# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/coroutine.trivial.awaitables/suspend_never.pass.cpp

## Purpose
This file provides coverage for `std::suspend_never` awaitable operations. The test checks the same awaitable API as `suspend_always` while expecting ready=true and no suspension.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, `std::suspend_never`, local `T`, local `H`, local `S`, local `test_trivial_awaitable_constexpr`.
The declared include surface is `<coroutine>`, `<type_traits>`, `<cassert>`, `<utility>`, `"test_macros.h"`.

## Control Flow
The test is organized around `check_suspend_constexpr`, `test_trivial_awaitable_constexpr`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `assert(t.await_ready() == expected);`; `static_assert(std::is_same<decltype(s.await_ready()), bool>::value, "");`; `assert(s.await_ready() == true);`; `assert(cs.await_ready() == true);`.

## Dependencies
standard headers `<coroutine>`, `<type_traits>`, `<cassert>`, `<utility>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 14 checked lines, including `assert(t.await_ready() == expected);` and `static_assert(std::is_same<decltype(s.await_ready()), bool>::value, "");`
