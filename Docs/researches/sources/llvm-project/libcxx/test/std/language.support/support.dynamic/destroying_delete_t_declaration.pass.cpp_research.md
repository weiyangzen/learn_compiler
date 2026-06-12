# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/destroying_delete_t_declaration.pass.cpp

## Purpose
This file provides declaration coverage for `std::destroying_delete_t` and `std::destroying_delete`. The file verifies that the tag type and inline tag object are declared with the expected availability constraints.

## Important APIs/Data Structures
Important surfaced APIs and local structures include `std::destroying_delete_t`, local `destroying_delete_t`, local `test_constexpr`.
The declared include surface is `<new>`, `<cassert>`, `<type_traits>`, `"test_macros.h"`, `"test_convertible.h"`.

## Control Flow
The test is organized around `test_constexpr`, `main`. `main` invokes the runtime/constexpr checks and returns zero after assertions pass.
Key checks are expressed through assertions or expected diagnostics such as `static_assert(std::is_default_constructible<std::destroying_delete_t>::value, "");`; `static_assert(!test_convertible<std::destroying_delete_t>(), "");`; `static_assert(&dd != &std::destroying_delete, "");`; `static_assert(test_constexpr(std::destroying_delete), "");`.

## Dependencies
standard headers `<new>`, `<cassert>`, `<type_traits>`; local test support `"test_macros.h"`, `"test_convertible.h"`

## Integration Points
Integrates with libc++ dynamic memory support tests for `<new>`, replacement allocation hooks, exception types, alignment tags, and allocation failure policy.

## Risks
Lit feature annotations narrow the configurations where the result is meaningful; changes to platform support may require revisiting those guards.

## Test/Build Signals
compile-and-run pass test lit annotations: `// UNSUPPORTED: c++03, c++11, c++14, c++17` assertion/diagnostic signals: 4 checked lines, including `static_assert(std::is_default_constructible<std::destroying_delete_t>::value, "");` and `static_assert(!test_convertible<std::destroying_delete_t>(), "");`
