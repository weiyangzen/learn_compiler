# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/is_sorted_until_comp.pass.cpp

## Purpose
This test validates `std::is_sorted_until` with `std::greater<int>`, ensuring returned iterators identify the end of the longest nonincreasing prefix.

## Important APIs/Data Structures
- `std::is_sorted_until(first, last, comp)`.
- `std::greater<int>` comparator.
- Forward, bidirectional, random-access, and raw pointer iterators.
- Binary arrays of lengths 1 through 4 and a C++20 constexpr smoke test.

## Control Flow
`test<Iter>` checks empty/singleton cases and enumerates all binary patterns up to length four, asserting exact returned iterator positions under descending comparator semantics. `test_constexpr` validates two representative arrays. `main` executes iterator categories and C++20 compile-time validation.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<iterator>`, `<cassert>`, and libc++ test helper headers.

## Integration Points
The file covers the comparator overload of classic sorted-prefix detection in libc++.

## Risks
Expected offsets must be interpreted under `std::greater<int>`, so ascending transitions are failures and descending/equal transitions continue the prefix. The test is focused on small exhaustive patterns.

## Test/Build Signals
Runtime assertions validate exact iterator returns. C++20 `static_assert(test_constexpr())` verifies constexpr support.
