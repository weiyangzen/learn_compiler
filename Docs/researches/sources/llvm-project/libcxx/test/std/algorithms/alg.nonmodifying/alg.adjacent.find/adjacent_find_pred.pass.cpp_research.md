# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.adjacent.find/adjacent_find_pred.pass.cpp

## Purpose
This file tests legacy predicate overload `std::adjacent_find(first,last,pred)`.

## Important APIs/Data Structures
The API is `std::adjacent_find` with an equivalence predicate, using `std::equal_to<int>` at runtime and constexpr function `eq` in C++20 mode.

## Control Flow
`main` verifies finding an adjacent equal pair, empty-range behavior, and no-match behavior on a suffix. `test_constexpr()` repeats positive and negative full-array cases.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<functional>`, `<iterator>`, and libc++ helpers `test_macros.h` and `test_iterators.h`.

## Integration Points
The test complements the default-comparison adjacent-find test and checks predicate dispatch through iterator wrappers.

## Risks
Predicate complexity counts are not verified here; ranges coverage handles more detailed projection/predicate behavior.

## Test/Build Signals
Runtime assertions are always used. C++20 constexpr support is guarded by `TEST_STD_VER > 17`.
