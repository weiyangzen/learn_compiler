# Research: sources/llvm-project/libcxx/test/std/algorithms/ranges_robust_against_differing_projections.pass.cpp

## Purpose
This C++20 test verifies that ranges algorithms accepting two projections can handle different projection types for different input ranges. It guards against implementations accidentally assuming one projection type or invoking the wrong one.

## Important APIs/data structures
The central helper is `test(Func&&, Input1&, Input2&, Args&&...)`, which calls both iterator/sentinel and range overload forms with forwarded extra arguments. The test data uses arrays/ranges and distinct projection callables passed to binary comparison algorithms.

## Control flow
`test_all` constructs input ranges and invokes two-range ranges algorithms that accept separate projections, such as comparison, search, mismatch/equal, set, merge, permutation, and lexicographical-style operations where applicable. Each call is made through both overload shapes so overload forwarding and projection storage are both covered.

## Dependencies
Depends on `<algorithm>`, `<array>`, `<functional>`, `<iterator>`, `<ranges>`, `<utility>`, and `test_macros.h`. It is disabled before C++20.

## Integration points
This is a robustness integration test for the ranges algorithm layer, especially overloads with `Proj1` and `Proj2` template parameters. It catches shortcuts that work only when projections have the same type.

## Risks
Because the test is primarily compile-and-run smoke coverage, a projection mix-up that coincidentally returns compatible values may be hard to diagnose. It also only covers algorithms present under the current standard mode.

## Test/build signals
Pass signals are successful runtime assertions or absence of failures inside `test_all`, plus `static_assert(test_all())`.
