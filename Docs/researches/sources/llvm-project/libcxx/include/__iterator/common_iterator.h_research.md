# Research: sources/llvm-project/libcxx/include/__iterator/common_iterator.h

## Purpose
Implements C++20 `std::common_iterator`, adapting distinct iterator and sentinel types into a single iterator type.

## Important APIs/Data Structures
Defines `common_iterator<I, S>`, helper proxy/postfix proxy types, constructors from iterator or sentinel, dereference/increment/operator->, comparisons, distance, `iter_move`, `iter_swap`, and `iterator_traits` specialization.

## Control Flow
A variant stores either iterator or sentinel. Operations assert the active alternative, dispatch iterator actions when holding an iterator, compare iterator/sentinel pairs according to concept support, and synthesize proxy objects for post-increment/arrow when the underlying iterator cannot directly provide the required result.

## Dependencies
Uses concepts, variant, pointer traits, readable/incrementable traits, iter_move/iter_swap, constructibility/convertibility traits, and assertions. Observed includes in this header: `__assert`, `__concepts/assignable.h`, `__concepts/constructible.h`, `__concepts/convertible_to.h`, `__concepts/copyable.h`, `__concepts/derived_from.h`, `__concepts/equality_comparable.h`, `__concepts/same_as.h`, `__config`, `__iterator/concepts.h`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iter_swap.h`, `__iterator/iterator_traits.h`, `__iterator/readable_traits.h`, `__memory/addressof.h`, `__type_traits/conditional.h`, `__type_traits/is_pointer.h`, `__type_traits/is_referenceable.h`, `__utility/declval.h`, `variant`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Enables ranges with separate sentinel types to interoperate with legacy APIs requiring a common iterator/sentinel type.

## Risks
Variant state correctness is critical; dereferencing a sentinel must be diagnosed. Proxy lifetime and `operator->` behavior are subtle, and comparisons must respect sentinel concepts without over-constraining.

## Test/Build Signals
Cover input and forward iterators, distinct sentinels, sized sentinels, proxy post-increment, arrow proxy, cross-type conversion/assignment, default construction, iter_move/iter_swap, and invalid-state assertions.
