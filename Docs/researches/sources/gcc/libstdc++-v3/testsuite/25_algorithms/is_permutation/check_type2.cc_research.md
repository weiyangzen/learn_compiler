# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/is_permutation/check_type2.cc

## Purpose
Compile-time return-type and overload-viability probe for is_permutation, using wrapper iterators and custom predicates/comparators to ensure the algorithm signature matches the standard contract.

## Important APIs/Data Structures
Algorithms under test: `is_permutation`. Local helper types: `X`, `Y`. Key local test functions: `predicate()`, `test1()`, `test2()`. Harness helpers come from `<testsuite_iterators.h>`.

## Control Flow
The file relies on compile-time instantiation rather than a runtime `main()` driver. The body follows a compact arrange-call-assert structure focused on one algorithm family and a few targeted scenarios.

## Dependencies
Standard headers: `<algorithm>`. libstdc++ testsuite headers: `<testsuite_iterators.h>`. DejaGnu directives constrain execution via `dg-do compile { target c++14 }`.

## Integration Points
Integrated as compile/link coverage, where overload resolution, template instantiation, and diagnostics are the primary observable outputs.

## Risks
Coverage is intentionally scenario-driven, so untested iterator, comparator, and value-category combinations remain possible blind spots.

## Test/Build Signals
Primary pass signal is successful compilation of the translation unit.
