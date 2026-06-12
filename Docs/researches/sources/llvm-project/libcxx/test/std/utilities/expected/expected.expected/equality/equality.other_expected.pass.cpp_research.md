# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/equality/equality.other_expected.pass.cpp

## Purpose
This libc++ conformance test covers comparison between two `std::expected<T, E>` objects. It checks same-state equality, mixed-state inequality, and comparison SFINAE when the held types are not equality comparable. The leading specification comments summarize the standard surface under test: template<class T2, class E2> requires (!is_void_v<T2>)   friend constexpr bool operator==(const expected& x, const expected<T2, E2>& y);

## Important APIs/Data Structures
- Primary library surface: `std::expected<T, E>`, focused on the `equality` test area.
- Standard APIs and traits referenced in the file include `expected`, `unexpect`.
- Local helper types/concepts: No local helper data structures beyond direct `std::expected`/`std::unexpected` instantiations.. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (11 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (8 checks).

## Dependencies
The test includes `<cassert>`, `<concepts>`, `<expected>`, `<type_traits>`, `<utility>`, `"test_comparisons.h"`, `"test_macros.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
The main risk is silent conformance drift in C++23 `std::expected` overload availability or observable state.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 85 source lines, 11 compile-time checks, 8 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test.
