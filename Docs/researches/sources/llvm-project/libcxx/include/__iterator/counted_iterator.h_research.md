# Research: sources/llvm-project/libcxx/include/__iterator/counted_iterator.h

## Purpose
Implements C++20 `std::counted_iterator`, pairing an iterator with a remaining element count.

## Important APIs/Data Structures
Defines `counted_iterator<I>`, `base()`, `count()`, dereference/arrow, increment/decrement, random-access arithmetic, comparisons with counted iterators and `default_sentinel_t`, `iter_move`, `iter_swap`, CTAD, and `iterator_traits` specialization.

## Control Flow
The adaptor stores current iterator and count. Increment advances current and decrements count; decrement does the reverse; random-access movement adjusts both in opposite directions. Equality with default sentinel is true at count zero, and distance is computed from count values.

## Dependencies
Uses iterator concepts, default sentinel, readable/incrementable traits, pointer traits, assertions, ordering, conditional types, and iter_move/iter_swap. Observed includes in this header: `__assert`, `__compare/ordering.h`, `__concepts/assignable.h`, `__concepts/common_with.h`, `__concepts/constructible.h`, `__concepts/convertible_to.h`, `__concepts/same_as.h`, `__config`, `__iterator/concepts.h`, `__iterator/default_sentinel.h`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iter_swap.h`, `__iterator/iterator_traits.h`, `__iterator/readable_traits.h`, `__memory/pointer_traits.h`, `__type_traits/add_pointer.h`, `__type_traits/conditional.h`, `__utility/move.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Used by ranges algorithms and views to represent a fixed-length range over an iterator without materializing an end iterator.

## Risks
The count is the source of end-state truth; arithmetic must update it consistently with current. Assertions guard dereference and movement past zero but cannot save incorrect external counts.

## Test/Build Signals
Cover input/forward/bidirectional/random-access bases, default sentinel comparison, distance arithmetic, decrement after increment, invalid dereference/increment assertions, CTAD, iterator_traits, iter_move, and iter_swap.
