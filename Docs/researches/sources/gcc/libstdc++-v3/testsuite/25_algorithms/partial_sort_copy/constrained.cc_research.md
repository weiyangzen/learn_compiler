# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partial_sort_copy/constrained.cc

## Purpose
This file exercises the C++20 constrained ranges overloads for the algorithm and checks both iterator/sentinel and range-based entry points. The main operations under test are ranges::partial_sort_copy, ranges::equal.

## Important APIs/Data Structures
Algorithm entry points exercised: partial_sort_copy, equal. Local test entry points/helpers: test01, test02. Important local types or aliases: __gnu_test::test_container, __gnu_test::test_range, __gnu_test::input_iterator_wrapper, __gnu_test::forward_iterator_wrapper, __gnu_test::random_access_iterator_wrapper. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints. `VERIFY` from `testsuite_hooks.h` is the main runtime assertion mechanism for postcondition checks. The file contains 1 `static_assert` check, so part of the API contract is enforced at compile time.

## Control Flow
The file is organized around helper tests (`test01`, `test02`) using 6 `VERIFY` assertions, 1 compile-time assertion to validate results. `main` simply runs the helper cases in sequence, which keeps each scenario isolated and easy to attribute when a failure appears. The constrained variants usually cover both iterator/sentinel pairs and range objects, and they often validate the returned iterator or `subrange` in addition to the rearranged elements.

## Dependencies
Direct headers: `<algorithm>`, `<random>`, `<vector>`, `testsuite_hooks.h`, `testsuite_iterators.h`. Ranges-based files depend on C++20 concepts and range machinery, typically exercised through libstdc++ iterator and range wrappers. Randomized tests depend on `<random>` for distribution-driven input generation and repeated invariant checking.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
The main limitation is scope: each file exercises a narrow overload family or scenario, with broader edge-case coverage delegated to neighboring tests in the same testsuite subtree.

## Test/Build Signals
DejaGnu directives: `dg-do run { target c++20 }`; `dg-require-cstdint ""`. Runtime signal: 6 `VERIFY` assertions guard the expected result. Compile-time signal: 1 `static_assert` check must pass.
