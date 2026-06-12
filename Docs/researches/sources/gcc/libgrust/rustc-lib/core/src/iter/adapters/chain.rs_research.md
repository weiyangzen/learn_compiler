# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/adapters/chain.rs

## Purpose
This file implements `Chain<A, B>`, the iterator adapter behind `Iterator::chain`, which yields all elements from a first iterator and then all elements from a second iterator of the same item type. Its design focuses on low-overhead state tracking for both forward and reverse iteration.

## Important APIs/data structures
- `pub struct Chain<A, B> { a: Option<A>, b: Option<B> }` stores each side in an `Option` so exhaustion can be represented by setting a side to `None`.
- `Chain::new(a, b)` constructs the adapter for use inside the iterator module.
- The local `fuse!` macro calls into one side and sets that side to `None` when the underlying iterator returns `None`.
- The local `maybe!` macro conditionally delegates into an iterator side without changing the fused state.
- `impl Iterator for Chain<A, B>` overrides `next`, `count`, `try_fold`, `fold`, `advance_by`, `nth`, `find`, `last`, and `size_hint`.
- `impl DoubleEndedIterator for Chain<A, B>` mirrors the forward logic with `next_back`, `advance_back_by`, and `nth_back`.
- `unsafe impl TrustedLen for Chain<A, B>` preserves exact-length guarantees when both inputs have them.

## Control flow
- Forward iteration starts with `a`. `next` and `find` use `fuse!(self.a...)`; once `a` is exhausted, the field becomes `None` and future calls skip it completely.
- `try_fold` and `fold` explicitly drain `a` first, then `b`, ensuring stable left-to-right semantics even for early-exit folds.
- `advance_by` and `nth` consume from `a` first and carry the remaining skip count into `b` only if necessary.
- Reverse iteration mirrors the same pattern from the `b` side: `next_back` exhausts `b` before falling back to `a`.
- `size_hint` combines both hints when both iterators are still present, otherwise forwards the surviving side's hint, and reports `(0, Some(0))` when both are exhausted.

## Dependencies
- Uses `crate::iter::{Iterator, DoubleEndedIterator, FusedIterator, TrustedLen}`.
- Uses `crate::ops::Try` for `try_fold`.
- Uses `crate::usize` for saturating/checked size computations.

## Integration points
- Exported by `iter/adapters/mod.rs` and re-exported again from `iter/mod.rs` as part of the public iterator API surface.
- Constructed by `Iterator::chain` in the iterator trait implementation outside this file.
- Works with `DoubleEndedIterator` and `TrustedLen` specialization paths so downstream consumers can preserve performance and exact-size knowledge.

## Risks
- The adapter intentionally tracks exhaustion with `Option` fields instead of wrapping sub-iterators in `Fuse`; that reduces layers but means correctness depends on the local fusion macros.
- Mixed forward and backward iteration can drive both `a` and `b` to `None`; state transitions must remain symmetric or edge cases around `nth_back`/`next` combinations could regress.
- `count` and size computations use additive arithmetic across both sides. Overflow behavior inherits iterator conventions and relies on checked/saturating helpers where used.

## Test/build signals
- The type is annotated with `#[must_use]`, `#[derive(Clone, Debug)]`, and `#[stable(feature = "rust1", since = "1.0.0")]`.
- The file embeds standard-library doc examples demonstrating type-level usage of `Chain`.
- No local test module appears in the inspected file; correctness signals come from trait contracts, documentation examples, and downstream iterator test coverage.
