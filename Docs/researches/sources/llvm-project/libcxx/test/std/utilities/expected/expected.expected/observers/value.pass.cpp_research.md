# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/observers/value.pass.cpp

## Purpose
This libc++ conformance test covers observer `value()` for `std::expected<T, E>`. It checks return types, const/ref-qualified overloads, value/error-state behavior, and assertion or exception semantics where the standard defines them. The leading specification comments summarize the standard surface under test: constexpr const T& value() const &; constexpr T& value() &; constexpr T&& value() &&; constexpr const T&& value() const &&;

## Important APIs/Data Structures
- Primary library surface: `std::expected<T, E>`, focused on the `observers` test area.
- Standard APIs and traits referenced in the file include `bad_expected_access`, `expected`, `move`, `same_as`, `unexpect`.
- Local helper types/concepts: `Error`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `testException`, `testAsConst`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (5 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (12 checks). A `testException()` path is guarded for exception-enabled builds and verifies propagation or rollback when a constructor or assignment throws. Observer tests bind the result through `decltype(auto)` or concept checks to catch accidental value-category or cv-qualification regressions.

## Dependencies
The test includes `<cassert>`, `<concepts>`, `<expected>`, `<type_traits>`, `<utility>`, `"test_macros.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
Observer overloads can regress by returning by value instead of reference, or by losing const/rvalue qualification. Exception paths must preserve the original object or propagate `bad_expected_access`/constructor exceptions exactly as specified.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 114 source lines, 5 compile-time checks, 12 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test. Exception-specific checks are compiled out under `TEST_HAS_NO_EXCEPTIONS` when present.
