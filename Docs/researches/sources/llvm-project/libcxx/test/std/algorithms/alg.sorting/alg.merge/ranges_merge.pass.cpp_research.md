# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.merge/ranges_merge.pass.cpp

## Purpose
Tests C++20 `std::ranges::merge` iterator and range overloads for constraints, result types, copying, stability, comparators, projections, and borrowed-range behavior.

## Important APIs/Data Structures
Uses `std::ranges::merge`, `std::ranges::merge_result`, `std::ranges::subrange`, `HasMergeIter`, `HasMergeRange`, `TracedCopy`, `IntAndID`, `Data`, `NonBorrowedRange`, and `MoveOnly`.

## Control Flow
Static assertions reject invalid input iterators, sentinels, output iterators, and non-mergeable types. Templated helpers merge many shape combinations across input and output iterator categories, verify returned `in1`, `in2`, and `out`, and test dangling for non-borrowed ranges. Later cases check one-copy behavior, stability, custom comparators, member invocation, projections, mixed projections, and boolean-testable comparator results.

## Dependencies
Depends on C++20 ranges/concepts, `almost_satisfies_types.h`, `MoveOnly.h`, `test_iterators.h`, and `../sortable_helpers.h`.

## Integration Points
Exercises the ranges merge customization layer and its interaction with `ranges::copy`, borrowed ranges, and projection-aware mergeability.

## Risks
A comment documents a sentinel/contiguous iterator limitation, leading to conditional sentinel selection. The file is broad and could mask which subcase failed without granular diagnostics.

## Test/Build Signals
Unsupported before C++20 and under `GCC-ALWAYS_INLINE-FIXME`; runtime and `static_assert(test())` run.
