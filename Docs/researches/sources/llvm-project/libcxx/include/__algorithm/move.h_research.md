# Research: sources/llvm-project/libcxx/include/__algorithm/move.h

## Purpose

`move.h` implements `std::move` over iterator ranges and internal policy-aware move results.

## Important APIs/Data Structures

`__move_impl`, `__move`, and public `move` return `__in_out_result`; specializations handle segmented iterators, bit iterators, and memmove-lowerable pointer pairs. Visible declarations/signals in this header include `_AlgPolicy`, `_InIter`, `_Sent`, `_OutIter`, `__move_impl`, `_Cp`, `_In`, `_Out`, `_InputIterator`, `_OutputIterator`, `__move`, `__iter_move`, `move`, `__for_each_segment`, ....

## Control Flow

The generic loop assigns `iter_move(first)` into the output and advances both iterators; optimized paths batch over segments or delegate to copy/trivial implementations.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/copy.h`, `__algorithm/copy_move_common.h`, `__algorithm/for_each_segment.h`, `__algorithm/in_out_result.h`, `__algorithm/iterator_operations.h`, `__algorithm/min.h` and support headers `__config`, `__fwd/bit_reference.h`, `__iterator/iterator_traits.h`, `__iterator/segmented_iterator.h`, `__type_traits/common_type.h`, `__type_traits/enable_if.h`, `__type_traits/is_constructible.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

Many algorithms depend on this for relocation-like element transfer under classic and ranges policies.

## Risks

Overlapping ranges use `move_backward` when needed; memmove lowering must only apply to safe assignment cases, and segmented output composition is boundary-sensitive.

## Test/Build Signals

Tests should cover move-only types, overlapping direction constraints, contiguous trivial types, bit iterators, segmented iterators, and final iterator results.
