# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/min_init_list_comp.pass.cpp

## Purpose
Tests `std::min(initializer_list<T>, comp)` using `std::greater<int>`.

## Important APIs/Data Structures
Uses initializer-list `std::min`, `std::greater<int>`, and integer result checks.

## Control Flow
All permutations of `{1,2,3}` are evaluated. With `greater`, the comparator-relative minimum is numeric `3`, and C++14+ repeats representative cases at compile time.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Confirms comparator-aware initializer-list min semantics and constexpr support.

## Risks
No duplicate or custom-state comparator cases are covered.

## Test/Build Signals
Unsupported in C++03; runtime assertions plus C++14+ `static_assert`.
