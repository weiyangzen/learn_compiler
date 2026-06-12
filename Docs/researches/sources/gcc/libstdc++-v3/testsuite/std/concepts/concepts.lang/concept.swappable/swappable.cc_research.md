# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.lang/concept.swappable/swappable.cc

## Purpose
Checks the `std::swappable` concept for simple types with and without ADL swap plus `const` qualification.

## Important APIs/Data Structures
The tested API is `std::swappable`, with local types `nu::S`, `nu::T`, and `nu::U` representing an ADL-swappable struct, a fallback-swappable struct, and a union with ADL swap.

## Control Flow
The file uses six `static_assert`s to encode whether the type itself and its `const` form should satisfy the concept.

## Dependencies
It only includes `<concepts>`.

## Integration Points
This is the concept-layer companion to the executable `ranges::swap` test in `swap.cc`.

## Risks
Coverage is intentionally narrow and does not probe proxies or mixed-type swap interactions.

## Test/Build Signals
Passing means the translation unit compiles with the expected `swappable` truth values.
