# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/adapters/flatten.rs

## Purpose
This file implements both `FlatMap` and `Flatten`, plus their shared engine `FlattenCompat`. Together they support one-level flattening of nested iterators and mapping-then-flattening of iterator items into inner iterators.

## Important APIs/data structures
- `pub struct FlatMap<I, U, F>` stores `inner: FlattenCompat<Map<I, F>, U::IntoIter>`.
- `pub struct Flatten<I>` stores `inner: FlattenCompat<I, <I::Item as IntoIterator>::IntoIter>`.
- `struct FlattenCompat<I, U>` holds `iter: Fuse<I>`, `frontiter: Option<U>`, and `backiter: Option<U>`.
- `FlatMap::new(iter, f)` constructs a `Map` first and then wraps it in `FlattenCompat`.
- `Flatten::new(iter)` wraps the outer iterator directly.
- `Iterator` and `DoubleEndedIterator` impls on `FlatMap` and `Flatten` are thin delegations to `FlattenCompat`.

## Control flow
- `FlattenCompat::next` loops until it can yield an element. It first drains `frontiter` if present; when that inner iterator ends, it clears `frontiter` and pulls the next outer item from `iter`, converting it with `into_iter`. If the outer iterator is exhausted, it falls back to `backiter`.
- `size_hint` only provides an exact upper bound when the outer fused iterator is already known empty and both cached inner iterators have exact upper bounds. Otherwise it reports a conservative lower bound plus `None` for the upper bound.
- `try_fold` drains `frontiter`, then folds the outer iterator by converting each outer item into a mid iterator and storing partially-consumed state back into `frontiter`, then drains `backiter`.
- `fold` rebuilds a logical concatenation of `frontiter`, mapped outer iterators, and `backiter`, then folds across that chain.
- `next_back` and `try_rfold` mirror the same state machine from the back using `backiter` first, then the outer iterator in reverse, then `frontiter`.
- `FlatMap` and `Flatten` inherit fused behavior when their outer iterators are fused.

## Dependencies
- Uses `crate::fmt` for `Debug`.
- Uses `crate::ops::Try` for short-circuiting fold variants.
- Depends on `super::Map` for `FlatMap`.
- Depends on `super::super::{Iterator, DoubleEndedIterator, Fuse, FusedIterator}`.

## Integration points
- Exported from `iter/adapters/mod.rs` as `FlatMap` and `Flatten`, then re-exported from `iter/mod.rs`.
- `FlatMap` is the implementation backing `Iterator::flat_map`.
- `Flatten` backs `Iterator::flatten`.
- `FlattenCompat` is private but central: it unifies the behavior of the two public adapters so optimizations or bugs there affect both APIs simultaneously.

## Risks
- The adapter caches partially consumed front/back inner iterators. Any bug in clearing or restoring those `Option<U>` fields would duplicate or skip elements.
- Upper-bound reporting is intentionally conservative; attempts to make it more aggressive could easily become unsound for nested iterators with unknown lengths.
- Reverse iteration requires both the outer iterator and all active inner iterators to satisfy `DoubleEndedIterator`; partial consumption state has to remain consistent across direction changes.
- Because `FlatMap` runs user closures to create inner iterators, side effects and panics can occur during state transitions.

## Test/build signals
- `FlatMap` is marked `#[stable(feature = "rust1", since = "1.0.0")]`; `Flatten` is `#[stable(feature = "iterator_flatten", since = "1.29.0")]`.
- Both adapters carry `#[must_use]` and `Debug`/`Clone` implementations gated on their parameters.
- The file contains documentation comments tying each type to its originating iterator method, but no local `mod tests` block was present in the inspected source.
