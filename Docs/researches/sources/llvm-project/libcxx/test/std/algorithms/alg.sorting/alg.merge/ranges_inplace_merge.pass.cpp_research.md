# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/ranges_inplace_merge.pass.cpp

## Purpose
Tests C++20 `std::ranges::inplace_merge` iterator/sentinel and range overloads, including constraints, comparator/projection support, stability, and complexity.

## Important APIs/Data Structures
Uses concepts `HasInplaceMergeIter` and `HasInplaceMergeRange`, `std::ranges::inplace_merge`, `std::ranges::subrange`, `std::array`, `counting_predicate`, `counting_projection`, `Data`, and `IntAndID`.

## Control Flow
Static assertions validate bidirectional, sentinel, and sortable requirements. Test helpers cover sorted halves with different lengths, duplicates, empty halves, and boundary middle positions over multiple iterator/sentinel forms. Later blocks test custom comparator, projection, stability by ID, and bounded comparison/projection counts.

## Dependencies
Requires C++20 ranges/concepts and libc++ helpers `almost_satisfies_types.h`, `counting_predicates.h`, `counting_projection.h`, and `test_iterators.h`.

## Integration Points
Exercises the ranges in-place merge API and return-iterator contract, including borrowed iterator behavior through subranges.

## Risks
Complexity assertions depend on the selected bound and helper counters. Stability checks use small representative arrays.

## Test/Build Signals
Unsupported before C++20; `test()` runs at runtime and via `static_assert`.
