# Research: sources/llvm-project/libcxx/include/__iterator/reverse_iterator.h

## Purpose
Implements `std::reverse_iterator`, adapting bidirectional/random-access iterators to traverse in reverse.

## Important APIs/Data Structures
Defines `reverse_iterator<Iter>`, `base`, dereference/arrow, increment/decrement, random-access arithmetic/indexing, comparisons including C++20 three-way comparison, `iter_move`, `iter_swap`, CTAD, `make_reverse_iterator`, and unwrap helpers.

## Control Flow
The adaptor stores the one-past-current base iterator. Dereference copies base, decrements, and dereferences; forward movement decrements the base; backward movement increments it; comparisons invert ordering by comparing base iterators in the opposite direction.

## Dependencies
Uses unwrap_iter, comparison concepts, iterator concepts/traits, iter_move/iter_swap, addressof, type traits, and declval. Observed includes in this header: `__algorithm/unwrap_iter.h`, `__compare/compare_three_way_result.h`, `__compare/three_way_comparable.h`, `__concepts/convertible_to.h`, `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iter_swap.h`, `__iterator/iterator.h`, `__iterator/iterator_traits.h`, `__memory/addressof.h`, `__type_traits/conditional.h`, `__type_traits/enable_if.h`, `__type_traits/is_assignable.h`, `__type_traits/is_convertible.h`, `__type_traits/is_nothrow_constructible.h`, `__type_traits/is_pointer.h`, `__type_traits/is_same.h`, `__utility/declval.h`. Feature/availability gates observed: C++20, C++03 compatibility.

## Integration Points
Used by reverse access functions, containers exposing reverse iterators, and algorithms needing reversed traversal.

## Risks
The off-by-one base invariant is fundamental; mistakes affect every dereference and comparison. ABI guard for the historical second member must not be broken.

## Test/Build Signals
Cover bidirectional and random-access bases, base invariant, comparisons/arithmetic/indexing, pointer and proxy arrow behavior, iter_move/iter_swap, CTAD/make helper, ABI macro modes, and constexpr use.
