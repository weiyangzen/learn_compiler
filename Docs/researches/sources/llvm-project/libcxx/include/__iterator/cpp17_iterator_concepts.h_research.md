# Research: sources/llvm-project/libcxx/include/__iterator/cpp17_iterator_concepts.h

## Purpose
Defines exposition-style C++20 concepts for checking the older Cpp17 iterator named requirements.

## Important APIs/Data Structures
Internal concepts include `__cpp17_iterator`, `__cpp17_input_iterator`, `__cpp17_forward_iterator`, `__cpp17_bidirectional_iterator`, `__cpp17_random_access_iterator`, and related readable/swappable helper constraints.

## Control Flow
The concepts test traditional iterator expressions, copy/move construction and assignment, dereference/increment/decrement/arithmetic, swappability, and legacy category relationships using `iterator_traits`.

## Dependencies
Uses boolean-testable, convertible_to, same_as, iterator_traits, constructibility/convertibility/signedness traits, forwarding, moving, and swapping. Observed includes in this header: `__concepts/boolean_testable.h`, `__concepts/convertible_to.h`, `__concepts/same_as.h`, `__config`, `__iterator/iterator_traits.h`, `__type_traits/is_constructible.h`, `__type_traits/is_convertible.h`, `__type_traits/is_signed.h`, `__type_traits/is_void.h`, `__utility/as_const.h`, `__utility/forward.h`, `__utility/move.h`, `__utility/swap.h`, `__undef_macros`. Feature/availability gates observed: C++20.

## Integration Points
Supports `iterator_traits` deduction and compatibility checks where libc++ must map pre-ranges iterator requirements into C++20 constraints.

## Risks
These are compatibility concepts, so over-tightening may reject legacy iterators accepted by old named requirements, while loosening may misclassify category support.

## Test/Build Signals
Use legacy iterators with partial member typedefs, proxy references, post-increment proxies, category inheritance, swappable/non-swappable values, and compile-fail cases for each missing requirement.
