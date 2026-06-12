# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/traits/marker.rs

## Purpose

This file defines marker traits that refine iterator behavioral guarantees without adding methods. These markers are used for optimization, specialization, and in-place collection behavior.

## Important APIs/Data Structures

- `pub trait FusedIterator: Iterator`
  - Stable marker meaning that once `next()` returns `None`, future calls stay `None`.
- `pub unsafe trait TrustedLen: Iterator`
  - Unstable unsafe marker meaning `size_hint` is exact, or `(usize::MAX, None)` when actual length exceeds `usize`.
- `pub unsafe trait InPlaceIterable: Iterator`
  - Unstable unsafe marker meaning each yielded item corresponds to at least one consumed element of the underlying source and can support in-place collection.
- Forwarding impls:
  - `impl<I: FusedIterator + ?Sized> FusedIterator for &mut I`
  - `unsafe impl<I: TrustedLen + ?Sized> TrustedLen for &mut I`

## Control Flow

There is almost no runtime control flow here because these are marker traits only. The important behavior is semantic: implementors opt into stronger postconditions that other iterator code can trust. The `&mut I` forwarding impls preserve those guarantees across mutable borrows.

## Dependencies

- Base `Iterator` trait
- `Fuse` adaptor is referenced in docs as the safe generic fallback for consumers needing fused behavior
- `SourceIter` is referenced in `InPlaceIterable` docs as the underlying source concept

## Integration Points

- `FusedIterator` is implemented by many concrete iterators in `range.rs` and `sources.rs`.
- `TrustedLen` is the safety boundary used by range and source iterators with exact or sentinel length semantics.
- `Iterator::fuse()` and specialization infrastructure can exploit `FusedIterator` to avoid redundant wrapper work.
- In-place iteration is a lower-level contract for collection internals and adapter pipelines.

## Risks

- `TrustedLen` is unsafe because incorrect length claims can break unsafe code and specialization assumptions.
- `FusedIterator` should not generally appear in user generic bounds according to the docs; consumers should call `.fuse()` instead.
- `InPlaceIterable` has subtle structural assumptions about source consumption and replacement that are easy to violate.

## Test/Build Signals

- `#[rustc_unsafe_specialization_marker]` on `FusedIterator` and `TrustedLen` is a strong compiler-coupling signal.
- The file’s short size and pure-marker design indicate most verification comes from downstream behavioral tests and specialization correctness rather than standalone unit logic.

