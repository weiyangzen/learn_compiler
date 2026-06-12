# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/max_init_list_comp.pass.cpp

## Purpose
Tests `std::max(initializer_list<T>, comp)` using `std::greater<int>`.

## Important APIs/Data Structures
Uses initializer-list `std::max`, `std::greater<int>`, and integer assertions.

## Control Flow
All permutations of `{1,2,3}` are evaluated. Under `greater`, the comparator-relative maximum is numeric `1`, which every runtime assertion checks; C++14+ adds constexpr cases.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms comparator-aware initializer-list max and constexpr support.

## Risks
Only a single stateless comparator and no duplicate/tie cases are covered.

## Test/Build Signals
Unsupported in C++03; runtime plus C++14+ `static_assert`.
