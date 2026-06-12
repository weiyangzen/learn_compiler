# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/ranges.replace.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::replace`, covering iterator/sentinel and range overloads, constraints, projections, convertibility, and dangling behavior.

## Important APIs/Data Structures
`std::ranges::replace`, concept probes, `boolean_testable.h`, custom `S` types, pointer-to-member projections, projection counters, iterator wrappers, and `std::same_as<Iter>` return checks.

## Control Flow
Compile-time checks reject invalid input, sentinel, writability, and predicate-comparison scenarios. Data helpers replace old values with new values and compare full arrays for iterator and range overloads. Extra cases cover projections, custom equality returning boolean-testable types, conversion from replacement value types, and temporary-range dangling behavior.

## Dependencies
Uses `<algorithm>`, `<array>`, `<ranges>`, assertions, `almost_satisfies_types.h`, `boolean_testable.h`, and `test_iterators.h`. Includes a Clang-cl warning suppression and excludes pre-C++20 standards.

## Integration Points
Serial ranges replace coverage for libc++ modifying algorithms, pairing with `ranges.replace_if.pass.cpp` and copy variants.

## Risks
Regressions may accept invalid constraints, ignore projections, return the wrong iterator, fail replacement value conversion, or mishandle temporary ranges.

## Test/Build Signals
Static concept assertions and runtime/constexpr assertions, including `static_assert(test())`, validate behavior.
