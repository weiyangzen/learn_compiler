# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.void/assign/assign.copy.pass.cpp

## Purpose
This libc++ conformance test covers copy assignment for `std::expected<void, E>`. It verifies copyability constraints and that assignment copies the held error/value without changing unrelated state. The leading specification comments summarize the standard surface under test: constexpr expected& operator=(const expected& rhs); Effects: - If this->has_value() && rhs.has_value() is true, no effects. - Otherwise, if this->has_value() is true, equivalent to: construct_at(addressof(unex), rhs.unex); has_val = false; - Otherwise, if rhs.has_value() is true, destroys unex and sets has_val to true. - Otherwise, equivalent to unex = rhs.error(). Returns: *this. Remarks: This operator is defined as deleted unless is_copy_assignable_v<E> is true and is_copy_constructible_v<E> is true.

## Important APIs/Data Structures
- Primary library surface: `std::expected<void, E>`, focused on the `assign` test area.
- Standard APIs and traits referenced in the file include `expected`, `in_place`, `same_as`, `unexpect`.
- Local helper types/concepts: `NotCopyConstructible`, `NotCopyAssignable`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `testException`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (8 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (19 checks). A `testException()` path is guarded for exception-enabled builds and verifies propagation or rollback when a constructor or assignment throws. The runtime cases walk through prior value/error state combinations so the active union member and `has_value()` flag change together.

## Dependencies
The test includes `<cassert>`, `<concepts>`, `<expected>`, `<type_traits>`, `<utility>`, `"../../types.h"`, `"test_macros.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
State-transition bugs can leave `has_value()` inconsistent with the active union member after value/error replacement. Copy constructor or assignment participation must stay SFINAE-friendly for non-copyable payloads. Exception paths must preserve the original object or propagate `bad_expected_access`/constructor exceptions exactly as specified.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 146 source lines, 8 compile-time checks, 19 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test. Exception-specific checks are compiled out under `TEST_HAS_NO_EXCEPTIONS` when present.
