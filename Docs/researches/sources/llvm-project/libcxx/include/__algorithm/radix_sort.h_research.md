# Research: sources/llvm-project/libcxx/include/__algorithm/radix_sort.h

## Purpose

`radix_sort.h` contains experimental/internal radix-sort machinery for unsigned integral keys and sortable traits.

## Important APIs/Data Structures

Important pieces include radix traits, histogram/bucket helpers, byte extraction, insertion-sort fallbacks, and recursive or pass-based distribution helpers in the header. Visible declarations/signals in this header include `_InputIterator`, `_OutputIterator`, `_Value`, `_Map`, `_Radix`, `__radix_sort_traits`, `__counting_sort_traits`, `_Integer`, `_ForwardIterator`, `_RandomAccessIterator`, `_RandomAccessIterator1`, `_RandomAccessIterator2`, `_BidirectionalIterator`, `_Ip`, ....

## Control Flow

The algorithm partitions values by radix digits, uses small-range comparison sorting when appropriate, and recursively or iteratively refines buckets until sorted.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/for_each.h`, `__algorithm/move.h` and support headers `__bit/bit_cast.h`, `__bit/bit_log2.h`, `__config`, `__cstddef/size_t.h`, `__functional/identity.h`, `__iterator/access.h`, `__iterator/distance.h`, `__iterator/iterator_traits.h`, `__iterator/move_iterator.h`, `__iterator/next.h`, ....

## Integration Points

It is an optimization-oriented sorting backend candidate rather than a public standard algorithm wrapper.

## Risks

Risks include endianness/byte extraction assumptions, signed versus unsigned transformations, temporary storage sizing, stability expectations, and fallback thresholds.

## Test/Build Signals

Tests should cover every supported unsigned width, already sorted/reverse/random inputs, duplicate-heavy data, boundary values, small fallback sizes, and sanitizer builds for buffer indexing.
