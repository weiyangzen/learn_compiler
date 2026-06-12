# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/swap/member.swap.pass.cpp

## Purpose
This libc++ conformance test covers member `swap` for `std::expected<T, E>`. It verifies member swap availability, conditional `noexcept`, and all held-state combinations. The leading specification comments summarize the standard surface under test: constexpr void swap(expected& rhs) noexcept(see below); Constraints: is_swappable_v<T> is true and is_swappable_v<E> is true and is_move_constructible_v<T> && is_move_constructible_v<E> is true, and is_nothrow_move_constructible_v<T> || is_nothrow_move_constructible_v<E> is true. Throws: Any exception thrown by the expressions in the Effects. Remarks: The exception specification is equivalent to: is_nothrow_move_constructible_v<T> && is_nothrow_swappable_v<T> && is_nothrow_move_constructible_v<E> && is_nothrow_swappable_v<E>

## Important APIs/Data Structures
- Primary library surface: `std::expected<T, E>`, focused on the `swap` test area.
- Standard APIs and traits referenced in the file include `expected`, `in_place`, `unexpect`.
- Local helper types/concepts: `NotSwappable`, `NotMoveConstructible`, `MoveMayThrow`, `SwapMayThrow`, `HasMemberSwap`, `MemberSwapNoexcept`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `swap`, `test`, `testException`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (14 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (64 checks). A `testException()` path is guarded for exception-enabled builds and verifies propagation or rollback when a constructor or assignment throws. Swap tests compare before/after payloads across same-state and cross-state swaps, with throwing helper types for rollback coverage.

## Dependencies
The test includes `<cassert>`, `<expected>`, `<type_traits>`, `<utility>`, `"../../types.h"`, `"test_macros.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
State-transition bugs can leave `has_value()` inconsistent with the active union member after value/error replacement. Exception paths must preserve the original object or propagate `bad_expected_access`/constructor exceptions exactly as specified.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 324 source lines, 14 compile-time checks, 64 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test. Exception-specific checks are compiled out under `TEST_HAS_NO_EXCEPTIONS` when present.
