# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.void/ctor/ctor.unexpected.move.pass.cpp

## Purpose
This libc++ conformance test covers move construction from `std::unexpected` for `std::expected<void, E>`. It verifies error-state construction from an unexpected rvalue, including move-only error paths. The leading specification comments summarize the standard surface under test: template<class G>   constexpr explicit(!is_convertible_v<G, E>) expected(unexpected<G>&& e); Let GF be G Constraints: is_constructible_v<E, GF> is true. Effects: Direct-non-list-initializes unex with std::forward<GF>(e.error()). Postconditions: has_value() is false. Throws: Any exception thrown by the initialization of unex.

## Important APIs/Data Structures
- Primary library surface: `std::expected<void, E>`, focused on the `ctor` test area.
- Standard APIs and traits referenced in the file include `expected`, `forward`, `is_constructible_v`, `move`, `unexpected`.
- Local helper types/concepts: `foo`, `NotConvertible`, `MyInt`, `Throwing`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `testInt`, `testMoveOnly`, `test`, `testException`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (6 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (6 checks). A `testException()` path is guarded for exception-enabled builds and verifies propagation or rollback when a constructor or assignment throws. Constructor tests are organized around compile-time participation checks followed by concrete value/error construction scenarios.

## Dependencies
The test includes `<cassert>`, `<expected>`, `<type_traits>`, `<utility>`, `"MoveOnly.h"`, `"test_macros.h"`, `"../../types.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
Move-only and moved-from observations are sensitive to accidentally copying or to forwarding the wrong value category. Constructor overload sets can become ambiguous with tag types, `unexpected`, initializer lists, or value-like `U` arguments. Exception paths must preserve the original object or propagate `bad_expected_access`/constructor exceptions exactly as specified.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 102 source lines, 6 compile-time checks, 6 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test. Exception-specific checks are compiled out under `TEST_HAS_NO_EXCEPTIONS` when present.
