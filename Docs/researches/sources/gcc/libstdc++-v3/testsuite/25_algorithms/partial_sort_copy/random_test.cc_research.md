# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partial_sort_copy/random_test.cc

## Purpose
This file is a randomized behavioral test that runs the algorithm over generated containers and varying sizes or pivots to validate high-level invariants across many layouts. The main operations under test are std::partial_sort_copy, std::is_sorted.

## Important APIs/Data Structures
Algorithm entry points exercised: partial_sort_copy, is_sorted. Important local types or aliases: testPartialSortCopy, __gnu_test::test_container, __gnu_test::random_access_iterator_wrapper, test_container<int, random_access_iterator_wrapper> Container. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints. `testsuite_containergen.h` supplies generated container instances for repeated randomized coverage across sizes and iterator wrappers. `VERIFY` from `testsuite_hooks.h` is the main runtime assertion mechanism for postcondition checks.

## Control Flow
`main` dispatches into a generator-driven functor. Each run chooses a size or pivot, executes the algorithm, and checks invariants such as sorted prefixes, partition boundaries, or nth-element ordering relations instead of a single exact arrangement.

## Dependencies
Direct headers: `<algorithm>`, `<random>`, `<vector>`, `testsuite_hooks.h`, `testsuite_iterators.h`, `testsuite_containergen.h`. Randomized tests depend on `<random>` for distribution-driven input generation and repeated invariant checking.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
The randomized structure gives broad invariant coverage but can make regressions harder to minimize to one tiny deterministic reproducer.

## Test/Build Signals
DejaGnu directives: `dg-options "-DSIMULATOR_TEST" { target simulator }`; `dg-do run { target c++11 }`; `dg-require-cstdint ""`. Runtime signal: 2 `VERIFY` assertions guard the expected result.
