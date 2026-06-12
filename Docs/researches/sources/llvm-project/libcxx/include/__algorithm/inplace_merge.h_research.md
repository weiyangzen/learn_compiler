# Research: sources/llvm-project/libcxx/include/__algorithm/inplace_merge.h

## Purpose

`inplace_merge.h` implements stable in-place merging of two adjacent sorted ranges, using a temporary buffer when possible and rotation otherwise.

## Important APIs/Data Structures

Important helpers are `__invert`, `__half_inplace_merge`, `__buffered_inplace_merge`, and the recursive/tail-recursive `__inplace_merge` overloads. Visible declarations/signals in this header include `_Predicate`, `__invert`, `_T1`, `_T2`, `_AlgPolicy`, `_Compare`, `_InputIterator1`, `_Sent1`, `_InputIterator2`, `_Sent2`, `_OutputIterator`, `_BidirectionalIterator`, `__p_`, `__half_inplace_merge`, ....

## Control Flow

The top-level helper measures both halves, allocates a buffer sized to the smaller half, then either buffer-merges or partitions around medians, rotates middle partitions, recursively merges the smaller side, and iterates on the larger side.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/lower_bound.h`, `__algorithm/min.h`, `__algorithm/move.h`, `__algorithm/rotate.h`, `__algorithm/upper_bound.h` and support headers `__config`, `__cstddef/ptrdiff_t.h`, `__functional/identity.h`, `__iterator/iterator_traits.h`, `__iterator/reverse_iterator.h`, `__memory/construct_at.h`, `__memory/destruct_n.h`, `__memory/unique_ptr.h`, `__memory/unique_temporary_buffer.h`, `__utility/move.h`, ....

## Integration Points

It integrates iterator policies, move algorithms, lower/upper bound, rotate, temporary-buffer ownership, and comparator reference wrapping for `std::inplace_merge`.

## Risks

Risks include exception safety around constructed buffer elements, stability at equality boundaries, comparator strict-weak-ordering violations, and off-by-one partition lengths after rotation.

## Test/Build Signals

Tests should cover unequal half sizes, insufficient buffer paths, move-only values, throwing moves/comparators, duplicates for stability, bidirectional iterators, and C++26 constexpr mode.
