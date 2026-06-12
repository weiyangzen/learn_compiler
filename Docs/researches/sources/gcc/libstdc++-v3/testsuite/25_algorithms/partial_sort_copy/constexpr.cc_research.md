# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partial_sort_copy/constexpr.cc

## Purpose
This file verifies that the algorithm participates correctly in constant evaluation and yields the expected compile-time result. The main operations under test are std::partial_sort_copy.

## Important APIs/Data Structures
Algorithm entry points exercised: partial_sort_copy. Local test entry points/helpers: test. The file contains 1 `static_assert` check, so part of the API contract is enforced at compile time.

## Control Flow
The file performs the algorithm call inside a `constexpr` helper or directly in constant evaluation and then seals the result with compile-time assertions.

## Dependencies
Direct headers: `<algorithm>`, `<array>`, `<functional>`. Comparator coverage depends on `<functional>` for `std::less` or equivalent ordering hooks.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic.

## Risks
The main limitation is scope: each file exercises a narrow overload family or scenario, with broader edge-case coverage delegated to neighboring tests in the same testsuite subtree.

## Test/Build Signals
DejaGnu directives: `dg-do compile { target c++20 }`. Compile-time signal: 1 `static_assert` check must pass.
