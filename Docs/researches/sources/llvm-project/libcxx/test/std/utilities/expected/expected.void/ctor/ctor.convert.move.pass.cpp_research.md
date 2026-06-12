# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.void/ctor/ctor.convert.move.pass.cpp

## Purpose
This libc++ conformance test covers converting move construction for `std::expected<void, E>`. It constructs from another `expected` object by rvalue and checks movement, conversion, and moved-from observations. The leading specification comments summarize the standard surface under test: template<class U, class G>   constexpr explicit(!is_convertible_v<G, E>) expected(expected<U, G>&& rhs); Let GF be G Constraints: - is_void_v<U> is true; and - is_constructible_v<E, GF> is true; and - is_constructible_v<unexpected<E>, expected<U, G>&> is false; and - is_constructible_v<unexpected<E>, expected<U, G>> is false; and - is_constructible_v<unexpected<E>, const expected<U, G>&> is false; and - is_constructible_v<unexpected<E>, const expected<U, G>> is false.

## Important APIs/Data Structures
- Primary library surface: `std::expected<void, E>`, focused on the `ctor` test area.
- Standard APIs and traits referenced in the file include `expected`, `forward`, `is_constructible_v`, `move`, `same_as`, `unexpect`.
- Local helper types/concepts: `CtorFromInt`, `NoCtorFromInt`, `CtorFrom`, `Data`, `ThrowingInt`, `canCstrFromExpected`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test`, `testException`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (11 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (7 checks). A `testException()` path is guarded for exception-enabled builds and verifies propagation or rollback when a constructor or assignment throws. Constructor tests are organized around compile-time participation checks followed by concrete value/error construction scenarios.

## Dependencies
The test includes `<cassert>`, `<concepts>`, `<expected>`, `<type_traits>`, `<utility>`, `"MoveOnly.h"`, `"test_macros.h"`, `"../../types.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
Move-only and moved-from observations are sensitive to accidentally copying or to forwarding the wrong value category. Constructor overload sets can become ambiguous with tag types, `unexpected`, initializer lists, or value-like `U` arguments. Exception paths must preserve the original object or propagate `bad_expected_access`/constructor exceptions exactly as specified.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 138 source lines, 11 compile-time checks, 7 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test. Exception-specific checks are compiled out under `TEST_HAS_NO_EXCEPTIONS` when present.
