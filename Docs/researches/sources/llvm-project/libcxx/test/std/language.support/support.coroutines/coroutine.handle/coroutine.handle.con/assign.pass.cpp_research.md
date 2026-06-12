# Research: sources/llvm-project/libcxx/test/std/language.support/support.coroutines/coroutine.handle/coroutine.handle.con/assign.pass.cpp

## Purpose
This file provides coverage for assigning `nullptr` to `std::coroutine_handle`. The helper verifies noexcept nullptr assignment, rejects assignment from raw `void*`, and confirms assigned handles become empty without changing object identity.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::coroutine_handle`, local `coroutine_handle`, local `Promise`, local `C`.
The declared include surface is `<coroutine>`, `<cassert>`, `<cstddef>`, `<type_traits>`, `"test_macros.h"`.

## Control Flow
The test is organized around `do_test`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `static_assert(std::is_nothrow_assignable<C&, std::nullptr_t>::value, "");`; `static_assert(!std::is_assignable<C&, void*>::value, "");`; `assert(c.address() == &dummy);`; `assert(c.address() == nullptr);`.

## Dependencies
standard headers `<coroutine>`, `<cassert>`, `<cstddef>`, `<type_traits>`; local test support `"test_macros.h"`

## Integration Points
Integrates with libc++ coroutine support tests for `<coroutine>`, covering both handle primitives and full coroutine lowering behavior expected by the standard library facade.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards. Coroutine tests depend on compiler coroutine lowering as well as libc++ wrapper semantics, so failures may cross library/compiler boundaries.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 6 checked lines, including `static_assert(std::is_nothrow_assignable<C&, std::nullptr_t>::value, "");` and `static_assert(!std::is_assignable<C&, void*>::value, "");`
