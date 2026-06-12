# Research: sources/llvm-project/libcxx/include/__iterator/move_iterator.h

## Purpose
Implements `std::move_iterator`, adapting an input iterator so dereference yields movable/rvalue references.

## Important APIs/Data Structures
Defines `move_iterator<Iter>`, constructors/conversions, `base`, dereference/arrow, increment/decrement/random-access operations, comparisons, arithmetic, `iter_move`, `iter_swap`, CTAD, and helper `make_move_iterator`.

## Control Flow
The adaptor stores the current iterator. Dereference forwards through `ranges::iter_move` in C++20 or casts dereference to rvalue in older modes; movement/arithmetic forward to the base iterator.

## Dependencies
Uses iterator concepts/traits, iter_move/iter_swap, comparisons, SFINAE/concepts, type traits, and move/declval helpers. Observed includes in this header: `__compare/compare_three_way_result.h`, `__compare/three_way_comparable.h`, `__concepts/assignable.h`, `__concepts/convertible_to.h`, `__concepts/derived_from.h`, `__concepts/same_as.h`, `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iter_swap.h`, `__iterator/iterator_traits.h`, `__iterator/move_sentinel.h`, `__iterator/readable_traits.h`, `__type_traits/conditional.h`, `__type_traits/enable_if.h`, `__type_traits/is_assignable.h`, `__type_traits/is_constructible.h`, `__type_traits/is_convertible.h`, `__type_traits/is_reference.h`, `__type_traits/is_same.h`, `__type_traits/remove_reference.h`, `__utility/declval.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20, C++03 compatibility.

## Integration Points
Used by algorithms and containers to move elements from a range without changing traversal logic.

## Risks
Reference type selection must handle proxy iterators and C++20 `iter_move` customizations. Comparisons and sized-sentinel operations must work across compatible base iterator types.

## Test/Build Signals
Cover pointers, custom iterators, proxy references, move-only values, cross-type conversion, random-access arithmetic, comparisons, make_move_iterator, iter_move/iter_swap, and C++20 concept behavior.
