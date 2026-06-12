# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.unique/unique.pass.cpp

## Purpose
This test validates legacy `std::unique` without an explicit predicate for integer and `unique_ptr`-like move-only values across forward iterator categories.

## Important APIs/Data Structures
The API is `std::unique(first,last)`. `test<Iter>()` covers integer arrays with multiple duplicate layouts. In C++11 and later, `test1<Iter>()` uses `std::unique_ptr<int, do_nothing>` to test movable ownership-like values without deleting stack integers.

## Control Flow
Each case initializes a small array, runs `std::unique`, checks the returned end of the compacted range, and asserts the compacted prefix. The main function runs forward, bidirectional, random-access, and raw pointer iterators for both value categories.

## Dependencies
It includes `<algorithm>`, `<cassert>`, `<memory>`, `<iterator>`, and helper headers `test_macros.h` and `test_iterators.h`.

## Integration Points
The file verifies classic algorithm behavior and works alongside predicate and ranges variants.

## Risks
Only the compacted prefix is checked; unspecified tail contents are ignored. The `do_nothing` deleter intentionally avoids ownership deletion and is test-only.

## Test/Build Signals
Runtime assertions run in all supported modes. For C++20 and later, `test_constexpr()` is checked with `static_assert`.
