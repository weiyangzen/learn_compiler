# Research: sources/llvm-project/libcxx/include/__algorithm/lexicographical_compare_three_way.h

## Purpose

`lexicographical_compare_three_way.h` implements C++20 `std::lexicographical_compare_three_way`.

## Important APIs/Data Structures

It defines fast and slow helper paths plus public comparator/default overloads using `__three_way_comp_ref_type` and `std::compare_three_way`. Visible declarations/signals in this header include `_InputIterator1`, `_InputIterator2`, `_Cmp`, `__lexicographical_compare_three_way_fast_path`, `__comp`, `__lexicographical_compare_three_way_slow_path`, `lexicographical_compare_three_way`, `__wrapped_comp_ref`, `move`.

## Control Flow

Random-access iterators precompute both lengths and compare a counted prefix; other iterators check end conditions each iteration, then return ordering by element comparison or length.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/min.h`, `__algorithm/three_way_comp_ref_type.h` and support headers `__compare/compare_three_way.h`, `__compare/ordering.h`, `__concepts/arithmetic.h`, `__config`, `__iterator/iterator_traits.h`, `__type_traits/common_type.h`, `__type_traits/is_constructible.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It bridges iterator algorithms with C++20 comparison category types.

## Risks

The comparator must return a comparison category, iterators must be copy constructible, and fast-path length arithmetic assumes signed integral difference types.

## Test/Build Signals

Tests should cover strong/weak/partial ordering comparators, prefix lengths, random-access and input iterators, empty ranges, and static assertions.
