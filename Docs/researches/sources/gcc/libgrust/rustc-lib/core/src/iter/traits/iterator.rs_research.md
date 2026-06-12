# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/traits/iterator.rs

## Purpose

This file defines the core `Iterator` trait and the overwhelming majority of shared iterator adapter and consumer methods in `core`. It is the central behavioral contract for Rust iteration, object safety, and lazy pipeline construction.

## Important APIs/Data Structures

- `pub trait Iterator`
  - Required items:
    - `type Item`
    - `fn next(&mut self) -> Option<Self::Item>`
  - Foundational default methods:
    - `size_hint`, `count`, `last`, `advance_by`, `nth`
    - Adapter constructors such as `step_by`, `chain`, `zip`, `map`, `filter`, `filter_map`, `enumerate`, `peekable`, `skip_while`, `take_while`, `map_while`, `skip`, `take`, `scan`, `flat_map`, `flatten`, `fuse`, `inspect`, `rev`, `copied`, `cloned`, `cycle`
    - Consumers such as `collect`, `partition`, `partition_in_place`, `is_partitioned`, `try_fold`, `try_for_each`, `fold`, `fold_first`, `all`, `any`, `find`, `find_map`, `try_find`, `position`, `rposition`, `max`, `min`, `sum`, `product`, `cmp`, `partial_cmp`, `eq`, ordering helpers, and sortedness checks
  - Internal specialization hook:
    - `unsafe fn __iterator_get_unchecked` gated on `TrustedRandomAccess`
- Forwarding impl:
  - `impl<I: Iterator + ?Sized> Iterator for &mut I`
- Imports many adapter structs from the surrounding `iter` module: `Chain`, `Map`, `Filter`, `Fuse`, `Flatten`, `Zip`, `Rev`, etc.

## Control Flow

The file builds the iterator ecosystem from a small base. Most methods are layered on `next`, `fold`, `try_fold`, `next_back`, or `size_hint`.

- Adapter methods typically just construct wrapper types, keeping iterators lazy.
- Basic consumers like `count`, `last`, `all`, `any`, `find`, `position`, `sum`, and `product` are expressed in terms of `fold` or `try_fold`.
- `try_fold` is especially central: it loops over `next()`, updates an accumulator, and short-circuits with the `Try` trait. Many higher-level methods reuse it through `ControlFlow` adapters.
- `partition` and `unzip` use `Extend` plus `extend_one`/`extend_reserve` hooks to build outputs efficiently.
- `partition_in_place` is one of the few imperative algorithms here: it repeatedly finds a false element from the front and a true element from the back, swaps them via mutable references, and counts the true partition.
- Comparison methods (`cmp`, `partial_cmp`, `eq`, `lt`, `ge`, etc.) run lockstep iteration against another `IntoIterator`.
- Sortedness checks track the previous element and compare adjacent pairs.

The reference impl forwards all behavior through `&mut I`, which keeps borrowed iterators participating in the full trait surface.

## Dependencies

- `crate::cmp::{self, Ordering}`
- `crate::ops::{Add, ControlFlow, Try}`
- Traits from sibling files: `FromIterator`, `IntoIterator`, `Extend`, `DoubleEndedIterator`, `ExactSizeIterator`, `Product`, `Sum`
- Adapter types from the parent iter module: `Chain`, `Map`, `Filter`, `FlatMap`, `Flatten`, `Peekable`, `Rev`, `Zip`, `Cycle`, `Copied`, `Cloned`, `StepBy`, `Take`, `Skip`, `Inspect`, and others
- `TrustedRandomAccess` specialization hook from `super::super`

## Integration Points

- This trait is re-exported publicly by `iter/traits/mod.rs` and effectively anchors the whole `core::iter` API.
- `iter/range.rs` and `iter/sources.rs` provide many concrete iterator implementations that depend on these default methods.
- `collect`, `sum`, `product`, reverse traversal, and ordering methods all connect this file to the other iterator trait files in this work item.
- The `rustc_on_unimplemented` diagnostics make this file a user-facing compiler integration point, not just a library trait definition.

## Risks

- This file is the protocol source of truth; a bad default method or broken adapter constructor has ecosystem-wide impact.
- Many methods may overflow (`count`, `position`) or never terminate on infinite iterators (`fold`, `collect`, `sum`) by design.
- Short-circuiting methods must leave iterator state resumable after early exit, which constrains implementors overriding `try_fold`.
- The internal unsafe specialization hook `__iterator_get_unchecked` depends on the correctness of `TrustedRandomAccess` implementors elsewhere.
- Because so many methods are layered on a few primitives, mistakes in custom `next`, `size_hint`, `fold`, or `try_fold` impls amplify widely.

## Test/Build Signals

- The file is intentionally huge and marked `ignore-tidy-filelength`, signaling that `Iterator` is maintained as a single canonical trait definition.
- It contains dense doc examples for nearly every method, indicating broad doc-test coverage and API-contract documentation.
- Numerous stable and unstable feature gates show that established methods coexist with actively evolving iterator APIs.
- An object-safety assertion helper (`fn _assert_is_object_safe(_: &dyn Iterator<Item = ()>) {}`) is a maintenance signal that trait object usability matters.

