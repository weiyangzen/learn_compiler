# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.unexpected/ctad.compile.pass.cpp

## Purpose
This libc++ conformance test covers class template argument deduction for `std::unexpected<E>`. It uses compile-only assertions to confirm `std::unexpected` deduction guides. The leading specification comments summarize the standard surface under test: template<class E> unexpected(E) -> unexpected<E>;

## Important APIs/Data Structures
- Primary library surface: `std::unexpected<E>`, focused on the `ctad.compile.pass` test area.
- Standard APIs and traits referenced in the file include `same_as`, `unexpected`.
- Local helper types/concepts: `Foo`. These helpers encode deleted operations, throwing operations, conversion behavior, ADL swap, or value-category probes.
- Test functions/scopes: `main` and inline test scopes.

## Control Flow
`static_assert` blocks first validate constraints, explicitness, traits, and overload participation (3 checks).

## Dependencies
The test includes `<concepts>`, `<expected>`. Shared libc++ helpers such as `../../types.h`, `test_macros.h`, `MoveOnly.h`, or `test_comparisons.h` are used only where explicitly included by this file.

## Integration Points
This file integrates with the libc++ lit test suite as a C++23-and-later `.pass.cpp` or `.compile.pass.cpp` check. It targets the implementation of `<expected>` and exercises overload resolution, exception specifications, constexpr evaluation, and observable value/error state transitions through the public API.

## Risks
The main risk is silent conformance drift in C++23 `std::expected` overload availability or observable state.

## Test/Build Signals
Lit directive: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20 Signal density: 20 source lines, 3 compile-time checks, 0 runtime assertions.
