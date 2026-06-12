# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/is_sorted.pass.cpp

## Purpose
This legacy algorithm test validates `std::is_sorted` with default less-than ordering over forward and stronger iterators. It exhaustively checks small binary sequences for sorted and unsorted outcomes.

## Important APIs/Data Structures
- `std::is_sorted(first, last)`.
- Iterator wrappers: forward, bidirectional, random-access, and raw pointer.
- C++20 `test_constexpr` checks simple sorted and unsorted arrays.
- Fixed arrays of length 1 through 4 with `0`/`1` values.

## Control Flow
`test<Iter>` checks empty ranges, singleton ranges, and every binary pattern of lengths 2, 3, and 4, asserting true only for nondecreasing sequences. `main` runs the test over iterator categories and statically asserts `test_constexpr` in C++20 and later.

## Dependencies
Includes `<algorithm>`, `<iterator>`, `<cassert>`, and libc++ `test_macros.h`/`test_iterators.h`.

## Integration Points
This file covers the classic sortedness predicate and ensures forward-iterator implementations work.

## Risks
The exhaustive small-pattern approach gives strong boundary coverage but not large-range performance coverage. It assumes natural integer ordering.

## Test/Build Signals
Runtime assertions validate each pattern. C++20 `static_assert(test_constexpr())` confirms constexpr behavior for representative cases.
