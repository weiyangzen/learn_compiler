# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/monadic/and_then.pass.cpp

## Purpose
This libc++ conformance test covers monadic `and_then` on `std::expected<T, E>`. It verifies success-path chaining, error propagation, value category forwarding, and constraints on returned `expected` types. The leading specification comments summarize the standard surface under test: <expected> template<class F> constexpr auto and_then(F&& f) &; template<class F> constexpr auto and_then(F&& f) const &; template<class F> constexpr auto and_then(F&& f) &&; template<class F> constexpr auto and_then(F&& f) const &&;

## Important APIs/Data Structures
- Primary library surface: `std::expected<T, E>`, focused on the `monadic` test area.
- Standard APIs and traits referenced in the file include `expected`, `forward`, `move`, `same_as`, `unexpected`.
- Local helper types/concepts: `LVal`, `CLVal`, `RVal`, `CRVal`, `RefQual`, `CRefQual`, `RVRefQual`, `RVCRefQual`, `UnexpectedLVal`, `UnexpectedCLVal`, `UnexpectedRVal`, `UnexpectedCRVal`, `UnexpectedRefQual`, `UnexpectedCRefQual`, `UnexpectedRVRefQual`, `UnexpectedRVCRefQual`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `test_val_types`, `test_sfinae`, `test_move_only_error_type`, `test`, `main`.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (13 checks). `test()` then constructs representative objects and uses runtime `assert` checks for observable state (17 checks). Separate helper functions cover success-state invocation, error-state short-circuiting, ref-qualified overloads, and move-only error propagation.

## Dependencies
The test includes `<cassert>`, `<concepts>`, `<expected>`, `<memory>`, `<type_traits>`, `<utility>`, `"../../types.h"`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
Callable constraints must reject invalid return types without instantiating ill-formed function bodies.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 312 source lines, 13 compile-time checks, 17 runtime assertions. The core path is constexpr-friendly and is also enforced with `static_assert(test())`. A `main(int, char**)` entry point runs the same checks as a libc++ `.pass.cpp` test.
