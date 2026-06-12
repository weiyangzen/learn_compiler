# Research: sources/llvm-project/libcxx/include/__algorithm/iterator_operations.h

## Purpose

`iterator_operations.h` centralizes iterator operations behind algorithm policies for classic and ranges algorithms.

## Important APIs/Data Structures

`_IterOps<_ClassicAlgPolicy>` and C++20 `_IterOps<_RangeAlgPolicy>` expose value/difference/category aliases plus `advance`, `distance`, `iter_move`, `iter_swap`, `next`, `prev`, and `__advance_to`. Visible declarations/signals in this header include `_AlgPolicy`, `_IterOps`, `_RangeAlgPolicy`, `_Iter`, `_ClassicAlgPolicy`, `_Distance`, `_Iter1`, `_Iter2`, `_Iterator`, `_InputIter`, `_BiDirIter`, `_RandIter`, `move`, `__validate_iter_reference`, ....

## Control Flow

Classic operations forward to `std::advance`, `std::distance`, `std::iter_swap`, and checked `std::move(*it)` semantics; ranges operations forward to `ranges::` customization points.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/iter_swap.h`, `__algorithm/ranges_iterator_concept.h` and support headers `__assert`, `__config`, `__iterator/advance.h`, `__iterator/distance.h`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iter_swap.h`, `__iterator/iterator_traits.h`, `__iterator/next.h`, `__iterator/prev.h`, ....

## Integration Points

Most algorithm internals depend on this file to switch behavior between classic iterators and ranges iterator concepts without duplicating algorithms.

## Risks

The reference validation static assert can surface non-conforming iterators; sentinel advancement for input/bidirectional/random-access categories has subtle signed-distance behavior.

## Test/Build Signals

Tests should cover classic and ranges policies, proxy/value dereference `iter_move`, negative bidirectional advance, random-access sentinel bounds assertions, and category aliases.
