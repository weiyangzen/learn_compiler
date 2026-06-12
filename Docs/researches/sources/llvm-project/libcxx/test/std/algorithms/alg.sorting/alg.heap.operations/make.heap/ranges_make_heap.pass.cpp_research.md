# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/make.heap/ranges_make_heap.pass.cpp

## Purpose
Tests C++20 `std::ranges::make_heap` iterator/sentinel and range overloads, including constraints, return type, comparator, projection, and dangling behavior.

## Important APIs/Data Structures
Uses `std::ranges::make_heap`, `std::array`, `std::ranges::subrange`, `std::ranges::dangling`, `std::sortable`, `ComparatorNotCopyable`, and `verify_heap`.

## Control Flow
Static concept checks reject non-random-access, invalid sentinels, bad comparators, and const iterators. Runtime helpers compare exact heapified arrays for many inputs and iterator categories, then test `greater`, member projections, member comparator invocation, and temporary-range dangling results.

## Dependencies
Depends on ranges/concepts, `<memory>` for `std::to_address`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
Verifies the ranges customization layer over heap construction and its conformance with borrowed range and projection semantics.

## Risks
The test asserts exact heap layouts, which can be implementation-sensitive. That is useful for libc++ regression detection but can require updates after valid algorithm rewrites.

## Test/Build Signals
Unsupported before C++20. `test()` is run at runtime and under `static_assert`.
