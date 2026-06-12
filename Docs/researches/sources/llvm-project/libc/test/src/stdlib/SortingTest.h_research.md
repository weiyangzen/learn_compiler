# Research: sources/llvm-project/libc/test/src/stdlib/SortingTest.h

## Purpose
`sources/llvm-project/libc/test/src/stdlib/SortingTest.h` is a reusable test fixture for libc sorting implementations with `qsort`-style signatures. It provides a broad integer-array conformance matrix and an element-size stress test used by heap-sort and quick-sort wrappers.

## Important APIs/Data Structures
The key type is `SortingRoutine`, a pointer to `void(void *, size_t, size_t, int (*)(const void *, const void *))`. The fixture supplies `int_compare`, `int_sort`, many `test_*` methods, and the `LIST_SORTING_TESTS(Name, Func)` macro that emits individual `TEST_F` cases.

## Control Flow
Each generated test passes the target sort routine to a helper, sorts fixed arrays, and validates order or exact contents. The `test_different_elem_size` path fills a byte buffer with encoded values for element sizes from 0 through 150 and verifies that swaps preserve every byte of every element.

## Dependencies
Dependencies are `src/__support/macros/config.h` and `test/UnitTest/Test.h`. Including wrappers provide `qsort_util.h` routines and the concrete function pointer.

## Integration Points
It integrates with `heap_sort_test.cpp` and `quick_sort_test.cpp`, giving both internal sort algorithms identical behavioral coverage before they are used by public `qsort` paths.

## Risks
Risks include no stability guarantee checks because C `qsort` is not stable, and no adversarial comparator side effects beyond ordinary integer comparison. The element-size test is valuable for byte-copy bugs but does not inspect algorithmic complexity.

## Test/Build Signals
Build signal: macro-generated typed fixtures compile for each supplied sort function. Test signal: sorted, reverse-sorted, duplicate, tiny, singleton, and varied-element-size inputs produce ascending byte-preserving results.
