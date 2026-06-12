# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/ranges.min_element.pass.cpp

## Purpose
This C++20 conformance test verifies `std::ranges::min_element` for iterator/sentinel and range overloads. It checks constraints, returned iterator identity, comparator/projection semantics, borrowed and dangling behavior, and constexpr compatibility.

## Important APIs/Data Structures
- `std::ranges::min_element` overloads returning `I` or `borrowed_iterator_t<R>`.
- Concept probe `HasMinElement`.
- Iterator wrappers for forward, bidirectional, random access, and raw pointer cases.
- Local `Immobile` type ensures the algorithm works without moving/copying elements.

## Control Flow
Static assertions ensure only valid ranges with strict weak ordering can call the algorithm. Helper templates run empty, singleton, ordered, reversed, and duplicate minimum cases for both iterator/sentinel and subrange overloads. Additional functions cover borrowed arrays, `std::ranges::greater`, value and pointer projections, immobile arrays, and temporary ranges returning `std::ranges::dangling`. `test` aggregates these cases and is used by both runtime and compile-time execution.

## Dependencies
Uses `<algorithm>`, `<array>`, `<functional>`, `<ranges>`, and libc++ `test_iterators.h`/`test_macros.h`.

## Integration Points
The file validates the libc++ ranges min-element implementation and its interaction with range borrowing and projection invocation.

## Risks
The first minimum must be returned for duplicate minima. Projection tests include pointer-ordering semantics, which can expose incorrect projection invocation or comparator argument ordering. Dangling return type checks depend on standard borrowed-range rules.

## Test/Build Signals
Runtime asserts validate iterator positions and dereferenced values. `static_assert(test())` confirms the algorithm and test helpers work in constant evaluation.
