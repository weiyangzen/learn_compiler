# Research: sources/llvm-project/libcxx/include/__algorithm/make_heap.h

## Purpose

`make_heap.h` implements `std::make_heap`, turning a random-access range into a heap.

## Important APIs/Data Structures

`__make_heap` uses `_IterOps`, `__sift_down`, `__sift_up`, and comparator reference wrapping; public overloads supply classic policy and `__less<>`. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_RandomAccessIterator`, `__make_heap`, `make_heap`, `move`.

## Control Flow

For ranges with more than one element it sifts down parent nodes from the last internal node toward the root, with an optimization for assumed child pairs.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/push_heap.h`, `__algorithm/sift_down.h` and support headers `__config`, `__iterator/iterator_traits.h`, `__type_traits/is_arithmetic.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It is the construction primitive used by heap algorithms and partial sorting.

## Risks

Random-access indexing, comparator strictness, and the even/odd child-count optimization affect correctness at the last parent.

## Test/Build Signals

Tests should cover empty/singleton/two-element ranges, odd and even lengths, custom comparators, duplicates, and consistency with `is_heap`.
