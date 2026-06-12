# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/alg.sorting/assert.sort.invalid_comparator/assert.sort.invalid_comparator.pass.cpp

## Purpose
This debug-hardening test ensures libc++ sorting algorithms diagnose comparators that violate strict weak ordering, including invalid ordering matrices, NaN-containing float comparisons, and irreflexive failures.

## Important APIs/Data Structures
It uses `SortingFixture`, `ComparisonResults`, and string data constants `SORT_DATA` and `NTH_ELEMENT_DATA`. `FloatContainer` wraps `float` and exposes `operator<`; NaN values intentionally break equivalence transitivity. Assertion checks are made through `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
`main` runs `check_oob_sort_read`, `check_oob_nth_element_read`, `check_nan_floats`, and `check_irreflexive`. The first two use generated pointer fixtures with invalid comparison tables. The NaN path shuffles float data and applies sort, stable_sort, heap sort, and ranges equivalents. The irreflexive path uses `std::greater_equal<int>` on a one-element vector.

## Dependencies
The file includes algorithm, ranges, map/set/vector/string, random, memory, limits, and the two local helper headers. Lit requires Unix headers, C++20, debug hardening, and verbose abort availability.

## Integration Points
It exercises libc++ comparator validation in classic and ranges sorting APIs: sort, stable_sort, make_heap/sort_heap, partial_sort, partial_sort_copy, and nth_element.

## Risks
The test is tied to debug-mode assertion messages and validation coverage. Comparator diagnostics must remain strict without rejecting valid comparators.

## Test/Build Signals
Passing means invalid comparators produce explicit assertions rather than out-of-bounds reads or silently incorrect sorted output.
