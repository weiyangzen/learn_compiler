# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/range.rs

## Purpose
This file defines Rust’s built-in range endpoint types and the `RangeBounds` abstraction used for slicing, containment checks, and collection range APIs. It is the core library representation behind syntax like `..`, `a..b`, `a..=b`, and tuples of `Bound`s.

## Important APIs/data structures
- Range structs and lang items:
  - `RangeFull`
  - `Range<Idx>`
  - `RangeFrom<Idx>`
  - `RangeTo<Idx>`
  - `RangeInclusive<Idx>`
  - `RangeToInclusive<Idx>`
- `enum Bound<T>` with `Included`, `Excluded`, `Unbounded`.
- `trait RangeBounds<T>` with:
  - `start_bound`
  - `end_bound`
  - unstable `assert_len`
  - default `contains`
- `RangeInclusive<usize>::into_slice_range` for slice-index conversion.
- Methods on range types such as `contains`, `is_empty`, `new`, `start`, `end`, and `into_inner`.

## Control flow
- Each range type mainly stores bounds and exposes simple predicates or formatting.
- `contains` on concrete range structs usually forwards to the default `RangeBounds::contains`.
- `RangeInclusive` tracks an extra `exhausted` flag so an iterator can become observably empty even if `start` and `end` values are left unspecified after exhaustion.
- `assert_len` normalizes any `RangeBounds<usize>` into an exclusive `Range<usize>`, translating inclusive endpoints with `checked_add(1)` and routing overflow/order/length failures to slice panic helpers.
- `RangeBounds` impls cover both owned bounds and borrowed variants, plus tuples of `Bound`s for collection APIs.

## Dependencies
- `crate::fmt` and `crate::hash::Hash` for formatting and derives.
- Slice indexing panic helpers from `crate::slice::index`.
- Compiler lang items for the syntax-backed range structs and inclusive-range constructor.

## Integration points
- Used by slice/array/string indexing, collection APIs like `BTreeMap::range`, iterator construction, and generic bounds logic.
- Re-exported by `ops/mod.rs` as the public range surface.
- Closely tied to `Index` implementations elsewhere, especially through `RangeInclusive<usize>::into_slice_range` and `RangeBounds::assert_len`.

## Risks
- Off-by-one and overflow behavior around inclusive end bounds is subtle, especially `usize::MAX` in slice contexts.
- `RangeInclusive`’s `exhausted` flag is semantically important; dropping it would break `contains`, `is_empty`, `Debug`, and equality/hash expectations after iteration.
- NaN/incomparable `PartialOrd` values intentionally make some ranges empty or non-containing; changing that would be observable.
- `assert_len` feeds unsafe indexing contracts, so any bug there can become memory unsafety downstream.

## Test/build signals
- The file is rich in doctest-style examples covering containment, emptiness, iteration expectations, and panic behavior.
- There is no local unit-test module; correctness is signaled by the breadth of range syntax usage across indexing, iterators, and collection APIs.
- Stable and unstable annotations show which behaviors are long-settled versus still experimental, especially `assert_len` and `Bound::cloned`.
