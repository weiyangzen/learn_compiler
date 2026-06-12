# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/partition/moveable.cc

## Purpose
This file focuses on move-only or move-sensitive value types so the algorithm is forced through its move semantics instead of silently relying on copies. The main operations under test are partition, std::copy.

## Important APIs/Data Structures
Algorithm entry points exercised: partition, copy. Local test entry points/helpers: test01. Important local types or aliases: Pred, __gnu_test::test_container, __gnu_test::forward_iterator_wrapper, __gnu_test::bidirectional_iterator_wrapper, __gnu_test::rvalstruct, test_container<rvalstruct, forward_iterator_wrapper> Fcontainer, test_container<rvalstruct, bidirectional_iterator_wrapper> Bcontainer. Iterator-category wrappers from `testsuite_iterators.h` force the algorithm through non-pointer iterator code paths and expose category-specific constraints. `testsuite_rvalref.h` contributes move-aware probe types such as `rvalstruct` that reveal accidental copies or invalid post-move handling. `VERIFY` from `testsuite_hooks.h` is the main runtime assertion mechanism for postcondition checks.

## Control Flow
The file is organized around helper tests (`test01`) using 6 `VERIFY` assertions to validate results. `main` simply runs the helper cases in sequence, which keeps each scenario isolated and easy to attribute when a failure appears.

## Dependencies
Direct headers: `<algorithm>`, `<functional>`, `testsuite_hooks.h`, `testsuite_rvalref.h`, `testsuite_iterators.h`. Comparator coverage depends on `<functional>` for `std::less` or equivalent ordering hooks.

## Integration Points
The file integrates with the libstdc++ testsuite through DejaGnu `dg-*` directives and shared `testsuite_*` helpers rather than through broader project build logic. Iterator wrapper types connect the test to the shared iterator conformance harness, making the result sensitive to category dispatch, proxy references, and non-contiguous traversal behavior.

## Risks
Move-aware probe types expose accidental copies, but subtle post-move-state bugs can still escape unless the file also checks final values explicitly.

## Test/Build Signals
DejaGnu directives: `dg-do run { target c++11 }`. Runtime signal: 6 `VERIFY` assertions guard the expected result.
