# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partial_sort/check_compare_by_value.cc

## Purpose
This file is a direct conformance test for the targeted standard algorithm, checking its observable postconditions with representative data and iterator wrappers. The main operations under test are std::partial_sort.

## Important APIs/Data Structures
Algorithm entry points exercised: partial_sort. Local test entry points/helpers: test01, test02, test03. Important local types or aliases: __gnu_test::test_container, __gnu_test::random_access_iterator_wrapper, __gnu_test::rvalstruct_compare_by_value V, test_container<V, random_access_iterator_wrapper> Container. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints. `testsuite_rvalref.h` contributes move-aware probe types such as `rvalstruct` that reveal accidental copies or invalid post-move handling. `VERIFY` from `testsuite_hooks.h` is the main runtime assertion mechanism for postcondition checks.

## Control Flow
The file is organized around helper tests (`test01`, `test02`, `test03`) using 8 `VERIFY` assertions to validate results. `main` simply runs the helper cases in sequence, which keeps each scenario isolated and easy to attribute when a failure appears.

## Dependencies
Direct headers: `<algorithm>`, `testsuite_hooks.h`, `testsuite_iterators.h`, `testsuite_rvalref.h`.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
Move-aware probe types expose accidental copies, but subtle post-move-state bugs can still escape unless the file also checks final values explicitly.

## Test/Build Signals
DejaGnu directives: `dg-do run { target c++11 }`. Runtime signal: 8 `VERIFY` assertions guard the expected result.
