# Research: sources/gcc/libstdc++-v3/include/bits/iterator_concepts.h

## Purpose
This C++20 internal header defines the iterator and indirect-call concepts, supporting traits, and customization-point objects that power ranges and modern algorithm constraints in libstdc++.

## Important APIs/data structures
- Sentinel values: `default_sentinel_t/default_sentinel` and `unreachable_sentinel_t/unreachable_sentinel`.
- Core traits: `iter_reference_t`, `iter_rvalue_reference_t`, `iter_difference_t`, `iter_value_t`, `iter_common_reference_t`.
- Trait backfills: `incrementable_traits`, `indirectly_readable_traits`, and layered `__iterator_traits`.
- Customization-point objects:
  - `ranges::iter_move`,
  - `ranges::iter_swap`,
  - internal `ranges::__access::__begin`.
- Core iterator concepts: `weakly_incrementable`, `input_or_output_iterator`, `sentinel_for`, `sized_sentinel_for`, `input_iterator`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, `contiguous_iterator`.
- Indirect callable and algorithm concepts: `indirectly_writable`, `indirectly_unary_invocable`, `indirect_binary_predicate`, `indirectly_movable`, `indirectly_copyable`, `indirectly_swappable`, `permutable`, `mergeable`, `sortable`.
- `projected` and `indirect_result_t` bridge iterators with projections and algorithm relation constraints.

## Control flow
- Trait selection starts by determining whether a type has nested iterator typedefs, only satisfies legacy C++17 iterator requirements, or needs fallback pointer/output handling; `__iterator_traits` specializes accordingly.
- `ranges::iter_move` chooses among three paths in order: ADL `iter_move`, `std::move(*it)` for lvalue dereference, or raw `*it` for prvalue-like dereference.
- `ranges::iter_swap` similarly prefers ADL `iter_swap`, then direct `ranges::swap(*a, *b)`, then move-exchange fallback via `__iter_exchange_move`.
- `__iter_concept_impl` computes the effective iterator concept from `iterator_concept`, then `iterator_category`, then a random-access fallback for primary-traits iterators.
- Higher-level concepts are layered incrementally: readability/writability, then incrementability, then traversal category, then algorithm-specific combinations like `sortable`.
- Internal range access for `__range_iter_t` chooses array begin, member `begin()`, or ADL `begin()` in that order.

## Dependencies
- `<concepts>` provides the base concept vocabulary.
- `<bits/ptr_traits.h>` contributes `to_address`.
- `<bits/ranges_cmp.h>` supplies `identity`, `ranges::less`, and comparison helpers.
- The file relies on broader type-trait and invoke infrastructure already present in libstdc++.

## Integration points
- Ranges algorithms and views depend on these concepts for overload participation and semantic guarantees.
- `std::iterator_traits`, `std::projected`, and indirect callable requirements for sorting/merging algorithms are all defined or completed here.
- `ranges::iter_move` and `ranges::iter_swap` are user-extensible via ADL, making this header a key handshake point between user iterator types and standard algorithms.
- Other internal headers, especially ranges and algorithm implementations, consume `__range_iter_t` and the indirect result/concept aliases defined here.

## Risks
- This file mixes compatibility support for legacy iterator patterns with strict C++20 concepts; small changes can unexpectedly enable or disable overloads across the ranges library.
- ADL-based customization points are intentionally extensible but prone to ambiguous lookup or surprising user overload interactions.
- Several traits use layered partial specializations and requires-clauses to resolve standard defect reports; incorrect ordering could reintroduce ambiguity or SFINAE breakage.
- Because the concepts here govern algorithm participation, regressions often surface as difficult compile-time errors rather than simple runtime failures.

## Test/build signals
- C++20 ranges and algorithm builds are the immediate compile signal, because nearly every constrained iterator path includes this header.
- Tests should cover custom iterators with and without nested typedefs, ADL `iter_move`/`iter_swap`, projected iterators, sentinel sizing, contiguous iterator detection, and algorithm concept satisfaction/failure cases.
- In-file references to LWG issues such as 3420, 3446, 3541, 3798, and PR 119469 indicate active standards-conformance and bug-regression pressure on specialization ordering and value-category handling.
