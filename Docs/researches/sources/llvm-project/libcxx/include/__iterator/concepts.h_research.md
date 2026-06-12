# Research: sources/llvm-project/libcxx/include/__iterator/concepts.h

## Purpose
Defines C++20 iterator and sentinel concepts used throughout libc++ ranges and iterator adaptors.

## Important APIs/Data Structures
Concepts include `indirectly_readable`, `indirectly_writable`, `weakly_incrementable`, `incrementable`, `input_or_output_iterator`, `sentinel_for`, `sized_sentinel_for`, `input_iterator`, `output_iterator`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, and `contiguous_iterator`, plus internal trait caches.

## Control Flow
The header composes lower-level concepts and traits into the standard iterator concept hierarchy. It derives an iterator concept from `iterator_concept`, `iterator_category`, or a random-access fallback for primary `iterator_traits`, then layers requirements for readability, writability, ordering, arithmetic, and addressability.

## Dependencies
Depends on comparison, constructibility, assignability, same_as/derived_from, object/type traits, incrementable/readable traits, iterator_traits, and pointer `to_address` support. Observed includes in this header: `__concepts/arithmetic.h`, `__concepts/assignable.h`, `__concepts/common_reference_with.h`, `__concepts/constructible.h`, `__concepts/copyable.h`, `__concepts/derived_from.h`, `__concepts/equality_comparable.h`, `__concepts/invocable.h`, `__concepts/movable.h`, `__concepts/predicate.h`, `__concepts/primary_template.h`, `__concepts/regular.h`, `__concepts/relation.h`, `__concepts/same_as.h`, `__concepts/semiregular.h`, `__concepts/totally_ordered.h`, `__config`, `__iterator/incrementable_traits.h`, `__iterator/iter_move.h`, `__iterator/iterator_traits.h`, `__memory/pointer_traits.h`, `__type_traits/add_pointer.h`, `__type_traits/common_reference.h`, `__type_traits/conditional.h`, `__type_traits/disjunction.h`, `__type_traits/enable_if.h`, `__type_traits/integral_constant.h`, `__type_traits/invoke.h`, `__type_traits/is_pointer.h`, `__type_traits/is_reference.h`, `__type_traits/is_referenceable.h`, `__type_traits/remove_cv.h`, `__type_traits/remove_cvref.h`, `__utility/forward.h`. Feature/availability gates observed: C++20.

## Integration Points
Central dependency for ranges algorithms, sentinels, iterator wrappers, and concept-constrained overloads.

## Risks
A small constraint error can broadly change overload resolution across libc++. The fallback concept and `disable_sized_sentinel_for` opt-out must match the standard exactly.

## Test/Build Signals
Run concept conformance tests for custom iterators across every category, sentinels with and without sizing, writable proxy references, contiguous pointer-like iterators, disabled sized sentinels, and negative compile tests.
