# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/minmax_init_list.pass.cpp

## Purpose
Tests `std::minmax(initializer_list<T>)`.

## Important APIs/Data Structures
Uses initializer-list `std::minmax`, `std::pair<int,int>`, and equality assertions.

## Control Flow
All six permutations of `{1,2,3}` are checked and must return `{1,3}`. C++14+ repeats the same cases with `static_assert`.

## Dependencies
Uses `<algorithm>`, `<utility>`, `<cassert>`, and `test_macros.h`.

## Integration Points
Validates initializer-list minmax overload and compile-time behavior from C++14 onward.

## Risks
No duplicate or complexity cases are covered here; comparator complexity is handled by the companion file.

## Test/Build Signals
Unsupported in C++03; runtime and C++14+ compile-time assertions.
