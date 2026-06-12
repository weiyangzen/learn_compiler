# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/adapters/fuse.rs

## Purpose
This file implements `Fuse<I>`, the adapter behind `Iterator::fuse`, which guarantees that once an iterator returns `None`, all subsequent pulls also return `None`. It also contains specialization machinery that avoids extra overhead when the wrapped iterator already implements `FusedIterator`.

## Important APIs/data structures
- `pub struct Fuse<I> { iter: Option<I> }` stores the underlying iterator and clears it on exhaustion for non-fused inputs.
- `Fuse::new(iter)` constructs the adapter.
- The `fuse!` macro delegates a method call and sets `iter` to `None` if it sees exhaustion.
- The `unchecked!` macro is used by the specialized path for `I: FusedIterator`, assuming `iter` is always `Some`.
- `impl Iterator`, `DoubleEndedIterator`, and `ExactSizeIterator` for `Fuse<I>` forward all operations through the internal specialization trait.
- `trait FuseImpl<I>` defines the shared dispatch surface for normal and specialized implementations.
- `unsafe impl TrustedRandomAccess for Fuse<I>` forwards random-access capability when the underlying iterator supports it.
- `unsafe impl SourceIter for Fuse<I>` and `unsafe impl InPlaceIterable for Fuse<I>` preserve inplace-iteration capabilities for fused sources.

## Control flow
- The public trait impls are thin shells that call `FuseImpl`.
- In the general `FuseImpl<I>` implementation, methods like `next`, `nth`, `find`, `next_back`, and `rfind` use the `fuse!` macro so the first observed `None` permanently transitions `iter` to `None`.
- Fold-style methods drain the underlying iterator and then explicitly set `self.iter = None`, ensuring later calls are fused even if the underlying iterator would otherwise resume.
- In the specialized `FuseImpl<I>` for `I: FusedIterator`, methods skip the `Option` checks and directly access the underlying iterator through `unchecked!`, relying on the invariant that this specialization never writes `None`.
- `__iterator_get_unchecked` and `SourceIter::as_inner` use `intrinsics::unreachable()` in the impossible `None` case for the specialized path.

## Dependencies
- Uses `crate::intrinsics` for unreachable intrinsics in specialized impossible states.
- Uses `crate::iter::adapters::zip::try_get_unchecked` to forward unchecked random access.
- Uses `crate::iter::adapters::SourceIter` and `super::InPlaceIterable`.
- Depends on `crate::iter::{Iterator, DoubleEndedIterator, ExactSizeIterator, FusedIterator, TrustedRandomAccess}` and `crate::ops::Try`.

## Integration points
- Exported by `iter/adapters/mod.rs` and re-exported from `iter/mod.rs`.
- Used directly by user code through `Iterator::fuse`.
- Also used internally by other adapters, notably `FlattenCompat`, to normalize outer-iterator exhaustion behavior.
- Preserves several internal optimization traits, so it participates in inplace-collection and random-access specialization pipelines.

## Risks
- The specialization invariant for `I: FusedIterator` is strong: the specialized path assumes `iter` is never `None`. Any future code that violates that invariant would turn ordinary exhaustion into undefined behavior via `intrinsics::unreachable()`.
- Random-access forwarding is unsafe and depends on `TrustedRandomAccess` contracts remaining valid after fusion.
- `SourceIter::as_inner` exposes inner mutable access under unsafe rules; fused wrappers must not invalidate those aliasing and lifetime assumptions.

## Test/build signals
- `Fuse<I>` is `#[derive(Clone, Debug)]`, `#[must_use]`, and `#[stable(feature = "rust1", since = "1.0.0")]`.
- The file includes `#[stable]`, `#[unstable]`, and `#[doc(hidden)]` markers around specialization and internal optimization traits.
- No local test module appears in the file; the main signals are specialization structure, trait bounds, and the explicit fused semantics documented at the type level.
