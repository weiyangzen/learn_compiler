# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.unexpected/swap/swap.free.pass.cpp

## Purpose
This libc++ conformance test covers free `swap` for `std::unexpected<E>`. It verifies ADL/free-function swap availability, conditional `noexcept`, and all held-state combinations. The leading specification comments summarize the standard surface under test: friend constexpr void swap(unexpected& x, unexpected& y) noexcept(noexcept(x.swap(y))); Constraints: is_swappable_v<E> is true. Effects: Equivalent to x.swap(y).

## Important APIs/Data Structures
- Primary library surface: `std::unexpected<E>`, focused on the `swap` test area.
- Standard APIs and traits referenced in the file include `swap`, `unexpected`.
- Local helper types/concepts: `NoexceptSwap`, `MayThrowSwap`, `NonSwappable`, `ADLSwap`, `ADLSwapNoexcept`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (6 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (2 checks). Swap tests compare before/after payloads across same-state and cross-state swaps, with throwing helper types for rollback coverage.

## Dependencies
The test includes `<cassert>`, `<concepts>`, `<expected>`, `<type_traits>`, `<utility>`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
State-transition bugs can leave `has_value()` inconsistent with the active union member after value/error replacement.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 70 source lines, 6 compile-time checks, 2 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test.
