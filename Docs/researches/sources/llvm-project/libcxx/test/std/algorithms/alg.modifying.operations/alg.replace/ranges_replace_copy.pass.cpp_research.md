# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/ranges_replace_copy.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::replace_copy`, validating copy-out replacement, result type, constraints, projections, and custom type convertibility.

## Important APIs/Data Structures
`std::ranges::replace_copy`, `std::ranges::replace_copy_result`, concept probes, `counting_projection`, iterator/output wrappers, custom `S` and `T` types, and `std::ranges::equal`.

## Control Flow
Static assertions test invalid input, sentinel, output, and comparison/writability constraints. Data helpers run both overload forms, assert result input/output iterators, and compare copied arrays. Later tests cover projections, projection call counts, and output value construction/conversion from custom types.

## Dependencies
Uses `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, `<utility>`, `almost_satisfies_types.h`, `counting_projection.h`, and `test_iterators.h`. C++20-only.

## Integration Points
Copy-producing ranges replace coverage within libc++; aligns with classic `replace_copy.pass.cpp` and PSTL replace-copy coverage.

## Risks
Regressions could mutate input, fail to replace only matching values, return wrong result members, ignore projections, or accept non-writable outputs.

## Test/Build Signals
Static concept checks, result-type checks, and runtime/constexpr assertions with `static_assert(test())` are the main signals.
