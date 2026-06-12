# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/dtor.pass.cpp

## Purpose
This libc++ conformance test covers destruction of `std::expected<T, E>`. It verifies destructor triviality conditions and that the active value or error alternative is destroyed exactly once. The leading specification comments summarize the standard surface under test: constexpr ~expected(); Effects: If has_value() is true, destroys val, otherwise destroys unex. Remarks: If is_trivially_destructible_v<T> is true, and is_trivially_destructible_v<E> is true, then this destructor is a trivial destructor.

## Important APIs/Data Structures
- Primary library surface: `std::expected<T, E>`, focused on the `dtor.pass` test area.
- Standard APIs and traits referenced in the file include `expected`, `in_place`, `is_trivially_destructible_v`, `unexpect`.
- Local helper types/concepts: `NonTrivial`, `TrackedDestroy`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (5 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (2 checks).

## Dependencies
The test includes `<cassert>`, `<expected>`, `<type_traits>`, `<utility>`, `<memory>`, `"test_macros.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
The main risk is silent conformance drift in C++23 `std::expected` overload availability or observable state.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 67 source lines, 5 compile-time checks, 2 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test.
