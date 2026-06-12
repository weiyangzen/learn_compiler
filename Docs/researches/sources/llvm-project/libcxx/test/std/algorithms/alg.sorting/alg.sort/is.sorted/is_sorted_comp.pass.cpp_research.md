# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/is_sorted_comp.pass.cpp

## Purpose
This test validates `std::is_sorted` with a custom comparator, using `std::greater<int>` to treat nonincreasing integer sequences as sorted.

## Important APIs/Data Structures
- `std::is_sorted(first, last, comp)`.
- `std::greater<int>`.
- Forward, bidirectional, random-access, and raw pointer iterators.
- Binary arrays of lengths 1 through 4.

## Control Flow
`test<Iter>` checks empty and singleton ranges, then enumerates binary patterns and asserts true only for sequences sorted under descending order. `test_constexpr` validates representative sorted/unsorted arrays under `std::greater<int>`. `main` runs iterator categories and C++20 constexpr checking.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<iterator>`, `<cassert>`, and libc++ test helper headers.

## Integration Points
The file covers the comparator overload for classic `is_sorted`.

## Risks
Assertions must remain comparator-relative; natural ascending cases are intentionally false. The test is small-range focused.

## Test/Build Signals
Runtime assertions cover all enumerated small patterns. `static_assert(test_constexpr())` validates C++20 constexpr behavior.
