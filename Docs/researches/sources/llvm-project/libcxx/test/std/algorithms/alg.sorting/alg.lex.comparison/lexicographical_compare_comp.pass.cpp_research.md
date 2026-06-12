# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.lex.comparison/lexicographical_compare_comp.pass.cpp

## Purpose
Tests comparator overload `std::lexicographical_compare(..., comp)` with `std::greater<int>`.

## Important APIs/Data Structures
Uses `std::lexicographical_compare`, `std::greater<int>`, C++17 input/forward/bidirectional/random-access iterator adapters, and raw pointers.

## Control Flow
`test<Iter1, Iter2>()` compares fixed integer ranges and shifted subranges under reversed ordering. `main()` enumerates all iterator pair combinations. A constexpr helper validates reversed ordering after C++17.

## Dependencies
Includes `<functional>`, iterator utilities, and `test_macros.h`.

## Integration Points
Verifies classic lexicographical comparison's comparator forwarding across mixed iterator categories.

## Risks
Manual enumeration is verbose and can miss newer iterator wrappers if the helper list changes elsewhere. The test does not count predicate calls.

## Test/Build Signals
Runtime assertions cover all iterator combinations; `static_assert(test_constexpr())` is enabled when `TEST_STD_VER > 17`.
