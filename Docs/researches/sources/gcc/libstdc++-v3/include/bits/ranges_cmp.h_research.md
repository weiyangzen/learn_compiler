# Research: sources/gcc/libstdc++-v3/include/bits/ranges_cmp.h

## Purpose

`ranges_cmp.h` provides the comparator and identity function objects used by range-aware algorithms. It is a small but central support header: it defines `std::identity` and the `std::ranges` comparison function objects with concept-constrained call operators and libstdc++-specific handling for pointer ordering.

## Important APIs and Data Structures

- `std::identity` is defined here so iterator and ranges code can depend on it without pulling in the older functional header stack.
- `std::__is_transparent` is forward-declared and used as the nested `is_transparent` marker for heterogeneous lookup/comparison.
- `ranges::__detail::__less_builtin_ptr_cmp` is a concept that detects the special case where `<` resolves to a built-in pointer comparison rather than an overloaded operator.
- The main range comparator function objects are:
  - `ranges::equal_to`
  - `ranges::not_equal_to`
  - `ranges::less`
  - `ranges::greater`
  - `ranges::greater_equal`
  - `ranges::less_equal`

Each comparator exposes a `static constexpr operator()` and `is_transparent`.

## Control Flow

Most comparator objects are direct wrappers around the corresponding relational expression, guarded by the appropriate concepts:

- `equal_to` and `not_equal_to` require `equality_comparable_with`.
- Ordering comparators require `totally_ordered_with`.

The important special case is `ranges::less`:

1. It checks `__less_builtin_ptr_cmp`.
2. If the operands are raw pointers using built-in `<`, it uses normal comparison during constant evaluation.
3. At runtime it converts pointers to `uintptr_t`-like integers and compares those values instead.
4. Otherwise it falls back to the ordinary `<` expression on the operands.

The remaining ordering predicates are defined in terms of `ranges::less`, which centralizes the pointer-ordering policy.

## Dependencies

- Includes `<bits/move.h>` and `<concepts>`.
- Enabled only for `__cplusplus > 201703L`; the `ranges` comparators are further gated by `__glibcxx_ranges`.
- Depends on libstdc++ internal trait `std::__detail::__not_overloaded_spaceship` when detecting safe built-in pointer ordering.

## Integration Points

- `ranges_algobase.h` uses `ranges::equal_to` as the default predicate for `ranges::equal`.
- `ranges_algo.h` uses `ranges::less` and friends throughout sorting, heap, binary-search, min/max, partition, and set algorithms.
- `identity` is the default projection for nearly every range algorithm layer above this file.
- Because these comparators are transparent and concept-constrained, they also serve as the default callable objects for heterogeneous and projected algorithm invocations.

## Risks

- Pointer comparison semantics are intentionally nontrivial. The runtime integer-cast path exists to avoid relying on unspecified built-in pointer ordering behavior for unrelated objects, but it means `ranges::less` is not just a thin alias for `<`.
- The pointer-special handling explicitly excludes some overloaded/operator-detected cases and does not cover function pointers, as noted in the comment referencing PR 93628.
- Since all algorithms default to these comparators, any bug here would have broad downstream impact across the whole ranges algorithm surface.

## Test and Build Signals

- The file is internal and intended to be re-exported through higher-level headers such as `<functional>` and the ranges/iterator stack.
- It is almost entirely compile-time constrained through concepts and `noexcept` expressions, so conformance is primarily validated through template instantiation and overload-resolution tests.
- The comment references LWG issue 3530 and a GCC PR, indicating targeted standards-conformance and bug-regression coverage is expected around these comparator semantics.

