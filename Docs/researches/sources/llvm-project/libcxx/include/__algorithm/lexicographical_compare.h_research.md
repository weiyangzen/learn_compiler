# Research: sources/llvm-project/libcxx/include/__algorithm/lexicographical_compare.h

## Purpose

`lexicographical_compare.h` implements lexicographical two-way comparison, including optimized pointer paths for trivial comparable data.

## Important APIs/Data Structures

`__lexicographical_compare` is the projection-aware loop; pointer overloads can use `__constexpr_memcmp`, `__constexpr_wmemcmp`, or vectorized `mismatch`; public overloads unwrap and rewrap iterators. Visible declarations/signals in this header include `_Iter1`, `_Sent1`, `_Iter2`, `_Sent2`, `_Proj1`, `_Proj2`, `_Comp`, `_Tp`, `_InputIterator1`, `_InputIterator2`, `_Compare`, `__lexicographical_compare`, `__invoke`, `__constexpr_memcmp`, ....

## Control Flow

The generic loop compares corresponding elements until one range ends or one element is less/greater; optimized paths compare contiguous memory then fall back to length.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/min.h`, `__algorithm/mismatch.h`, `__algorithm/simd_utils.h`, `__algorithm/unwrap_iter.h` and support headers `__config`, `__functional/identity.h`, `__iterator/iterator_traits.h`, `__string/constexpr_c_functions.h`, `__type_traits/desugars_to.h`, `__type_traits/enable_if.h`, `__type_traits/invoke.h`, `__type_traits/is_equality_comparable.h`, `__type_traits/is_integral.h`, `__type_traits/is_trivially_lexicographically_comparable.h`, ....

## Integration Points

It integrates with `mismatch`, SIMD utilities, trivial-comparison traits, iterator unwrapping, and classic public `lexicographical_compare`.

## Risks

Optimized paths must preserve comparator observability rules; volatile, non-identity projections, and non-total comparators intentionally avoid those shortcuts.

## Test/Build Signals

Tests should cover prefix cases, unequal elements, trivial byte-like pointers, wide characters when enabled, custom comparators/projections, and constexpr evaluation.
