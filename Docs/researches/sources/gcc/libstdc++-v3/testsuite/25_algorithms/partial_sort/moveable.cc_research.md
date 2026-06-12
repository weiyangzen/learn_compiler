# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partial_sort/moveable.cc

## Purpose
This file focuses on move-only or move-sensitive value types so the algorithm is forced through its move semantics instead of silently relying on copies. The main operations under test are partial_sort, std::copy.

## Important APIs/Data Structures
Algorithm entry points exercised: partial_sort, copy. Local test entry points/helpers: test1, test2, are_less, test3. Important local types or aliases: __gnu_test::test_container, __gnu_test::random_access_iterator_wrapper, __gnu_test::rvalstruct, std::partial_sort, test_container<rvalstruct, random_access_iterator_wrapper> Container. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints. `testsuite_rvalref.h` contributes move-aware probe types such as `rvalstruct` that reveal accidental copies or invalid post-move handling. `VERIFY` from `testsuite_hooks.h` is the main runtime assertion mechanism for postcondition checks.

## Control Flow
The file is organized around helper tests (`test1`, `test2`, `are_less`, `test3`) using 6 `VERIFY` assertions to validate results. `main` simply runs the helper cases in sequence, which keeps each scenario isolated and easy to attribute when a failure appears.

## Dependencies
Direct headers: `<algorithm>`, `testsuite_hooks.h`, `testsuite_iterators.h`, `testsuite_rvalref.h`.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
Move-aware probe types expose accidental copies, but subtle post-move-state bugs can still escape unless the file also checks final values explicitly.

## Test/Build Signals
DejaGnu directives: `dg-do run { target c++11 }`. Runtime signal: 6 `VERIFY` assertions guard the expected result.
