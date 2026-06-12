# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/is.heap/is_heap_until_comp.pass.cpp

## Purpose
Validates `std::is_heap_until(first, last, comp)` using `std::greater<int>`, so the tested heap relation is reversed from the default.

## Important APIs/Data Structures
Uses `std::is_heap_until`, `std::greater<int>`, raw arrays, `random_access_iterator<int*>`, and libc++ constexpr test macros.

## Control Flow
The test enumerates binary arrays and asserts exact violation offsets under the custom comparator. Empty and single-element ranges are checked with both raw pointers and wrapped random-access iterators.

## Dependencies
Depends on `<algorithm>`, `<functional>`, `<cassert>`, `<iterator>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
Complements the default-comparator `is_heap_until` test and supports the comparator-based `is_heap` consistency checks.

## Risks
The manually expanded table is large and brittle. Comparator semantics invert expected offsets, increasing the chance of human error during updates.

## Test/Build Signals
Runtime assertions cover all cases; a constexpr helper is enabled when `TEST_STD_VER > 17`.
