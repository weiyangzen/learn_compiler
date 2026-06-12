# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/is.heap/is_heap_until.pass.cpp

## Purpose
Tests `std::is_heap_until(first, last)` for default max-heap ordering and verifies that it returns the first iterator where heap ordering is violated.

## Important APIs/Data Structures
Uses `std::is_heap_until`, raw `int` arrays, `random_access_iterator<int*>`, and `TEST_CONSTEXPR` for C++20-era constexpr coverage.

## Control Flow
`test()` checks empty and one-element ranges, then many binary arrays of increasing sizes. Each assertion compares the returned iterator to a known offset. `main()` runs `test()` and the constexpr helper when enabled.

## Dependencies
Includes `<algorithm>`, `<cassert>`, `<iterator>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
Provides baseline expected offsets for the classic heap-until algorithm. Other heap tests use `is_heap_until` as a consistency oracle.

## Risks
Expected offsets are manually encoded and numerous, so maintenance mistakes can hide in repetitive blocks. The test focuses on integer binary arrays rather than richer value types.

## Test/Build Signals
Runtime assertions validate all cases; `test_constexpr()` is compiled for standards after C++17.
