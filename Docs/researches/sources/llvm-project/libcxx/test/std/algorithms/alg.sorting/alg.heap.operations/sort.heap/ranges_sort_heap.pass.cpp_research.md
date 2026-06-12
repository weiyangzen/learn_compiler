# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/sort.heap/ranges_sort_heap.pass.cpp

## Purpose
Tests C++20 `std::ranges::sort_heap`, including correctness, constraints, projections, comparators, dangling behavior, and complexity.

## Important APIs/Data Structures
Uses `std::ranges::sort_heap`, `std::array`, `std::ranges::subrange`, `std::ranges::dangling`, `std::sortable`, `verify_sorted`, and instrumented `Stats`/`MyInt` for complexity checks.

## Control Flow
Concept checks validate overload participation. `test_one` sorts heap-shaped arrays and checks exact sorted output and return iterator. Extra cases cover custom comparator, projection, member invocation, and dangling. `test_complexity()` mirrors the classic complexity test with a function comparator.

## Dependencies
Requires ranges/concepts, random/vector support, `test_macros.h`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
Exercises the ranges heap sort interface plus libc++ hardening-aware complexity accounting.

## Risks
The concept probes call `std::ranges::make_heap`, so sort-heap-specific constraint regressions could escape those probes. Complexity bounds are implementation-sensitive.

## Test/Build Signals
Unsupported before C++20. `main()` runs correctness and complexity, with `static_assert(test())` for constexpr-capable coverage.
