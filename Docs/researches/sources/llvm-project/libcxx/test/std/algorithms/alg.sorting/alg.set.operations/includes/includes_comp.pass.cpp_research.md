# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.set.operations/includes/includes_comp.pass.cpp

## Purpose
This file tests `std::includes` with an explicit comparator, using `std::greater<int>` over descending sorted inputs.

## Important APIs/Data Structures
- `std::includes(first1, last1, first2, last2, comp)`.
- `std::greater<int>` comparator.
- Descending arrays with duplicates for multiset inclusion checks.
- Iterator wrappers from C++17 input through raw pointers.

## Control Flow
`test<Iter1, Iter2>` mirrors the default-order test with arrays sorted descending. It validates empty range behavior, self-inclusion, subset/superset cases, suffix/prefix windows, and duplicate counts under `std::greater<int>`. `do_tests` runs all iterator category pairings; `main` runs normally and under C++20 `static_assert`.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<cassert>`, and libc++ test macro/iterator helpers.

## Integration Points
This test covers the comparator overload of classic `std::includes`.

## Risks
All inputs must be sorted consistently with `std::greater<int>`. Natural-order assumptions would invalidate the test.

## Test/Build Signals
Assertions verify correct boolean results across iterator combinations. C++20 `static_assert` checks constexpr availability.
