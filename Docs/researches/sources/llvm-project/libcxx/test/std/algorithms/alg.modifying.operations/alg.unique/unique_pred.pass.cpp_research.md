# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.unique/unique_pred.pass.cpp

## Purpose
This file tests legacy `std::unique(first,last,pred)` for integer and move-only pointer-like values while verifying predicate call counts.

## Important APIs/Data Structures
The API is `std::unique` with predicate. `count_equal` tracks comparisons. `Ptr` aliases `std::unique_ptr<int, do_nothing>` so duplicate compaction can be tested on movable values without deleting stack-owned integers.

## Control Flow
`test<Iter>()` runs integer duplicate scenarios, checking returned compacted-end iterator, compacted prefix, and `count_equal::count == size - 1`. `test1<Iter>()` repeats analogous cases for `Ptr` in C++11 and later. `main` enumerates forward, bidirectional, random-access, and raw pointers.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<memory>`, `<iterator>`, and helper headers `test_macros.h` and `test_iterators.h`.

## Integration Points
This test pairs with the non-predicate `unique.pass.cpp` and helps enforce classic algorithm complexity requirements.

## Risks
Tail contents after the returned iterator remain unspecified and are not checked. The static predicate counter is simple and single-threaded.

## Test/Build Signals
Runtime assertions run in all supported modes. `static_assert(test_constexpr())` is enabled for C++20 and later.
