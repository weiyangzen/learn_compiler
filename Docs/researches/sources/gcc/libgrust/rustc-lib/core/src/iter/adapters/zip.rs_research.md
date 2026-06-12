# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/adapters/zip.rs

## Purpose
This file implements `Zip<A, B>`, the adapter behind `Iterator::zip`, and defines the internal `TrustedRandomAccess` trait used to specialize zip for efficient indexed access. It supports both ordinary lockstep iteration and a high-performance specialization for exact random-access iterators.

## Important APIs/data structures
- `pub struct Zip<A, B> { a: A, b: B, index: usize, len: usize }` stores both iterators plus specialization state used only by the random-access path.
- `Zip::new(a, b)` delegates construction to the specialization trait `ZipImpl`.
- `Zip::super_nth` is a fallback implementation that repeatedly calls `next`.
- `trait ZipImpl<A, B>` defines `new`, `next`, `size_hint`, `nth`, `next_back`, and unsafe `get_unchecked`.
- The default `ZipImpl` implementation handles ordinary iterators.
- The specialized `ZipImpl` for `A: TrustedRandomAccess` and `B: TrustedRandomAccess` uses `index` and `len` to drive O(1) indexed reads.
- `pub unsafe trait TrustedRandomAccess` defines the contract for exact-size, cheap random-access iterators and side-effect reporting through `may_have_side_effect()`.
- `try_get_unchecked` and the private `SpecTrustedRandomAccess` trait allow callers to forward unchecked access without monomorphically proving the bound at every call site.

## Control flow
- In the general path, `next` pulls one item from `a` and one from `b`; if either side ends, zip ends.
- General `next_back` first equalizes lengths by dropping excess tail elements from the longer side, then pulls one pair from the back of both iterators.
- General `size_hint` takes the minimum lower and upper bounds from both inputs.
- In the specialized path, `new` precomputes `len = min(a.size(), b.size())` and starts `index = 0`.
- Specialized `next` returns pair `(__iterator_get_unchecked(index), __iterator_get_unchecked(index))` while `index < len`, then increments `index`.
- If one side's unchecked access may have side effects, the specialized path deliberately performs extra unchecked reads on the exhausted side to preserve the behavioral side effects of the baseline implementation.
- Specialized `nth` advances `index` with side-effect-preserving unchecked reads for skipped items, then falls back to `super_nth` for the terminal step.
- Specialized `next_back` decrements `len` and reads the pair at the new tail index, again handling side-effectful length equalization carefully before the first reverse access.

## Dependencies
- Uses `crate::cmp` and `crate::fmt::{self, Debug}`.
- Depends on parent iterator traits: `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `InPlaceIterable`, and `SourceIter`.
- Uses specialization and internal unsafe hooks such as `Iterator::__iterator_get_unchecked`.

## Integration points
- Exported by `iter/adapters/mod.rs` and re-exported from `iter/mod.rs`.
- `TrustedRandomAccess` is also re-exported and consumed by other adapters like `Map`, `Enumerate`, and `Fuse` to forward indexed iteration optimizations.
- `SourceIter` chooses the left iterator as the extractable source stage for inplace-iteration integration.
- `InPlaceIterable` is only implemented when the left side is inplace-iterable and `A::Item: Copy`, reflecting interaction with source drop semantics.

## Risks
- The specialized path is highly unsafe and relies on a strict `TrustedRandomAccess` contract covering size stability, one-shot indexed reads for non-`Clone` iterators, post-access allowed methods, and safe dropping after unchecked access.
- Side-effect preservation is subtle: zip sometimes performs unchecked reads whose values are discarded solely to emulate effects of the non-specialized implementation.
- The `Debug` implementation intentionally hides inner iterators for trusted-random-access zips because formatting after partial unchecked iteration may not be safe.
- Reverse iteration after unchecked access is constrained by the safety contract; regressions here could produce latent UB.

## Test/build signals
- `Zip` is `#[derive(Clone)]`, `#[must_use]`, and `#[stable(feature = "rust1", since = "1.0.0")]`.
- The file uses `#[doc(hidden)]`, `#[unstable(feature = "trusted_random_access", issue = "none")]`, and `#[rustc_specialization_trait]` to signal internal-only optimization machinery.
- No local test module appears in the inspected file; correctness is signaled through detailed safety documentation on `TrustedRandomAccess` and stable/unstable trait annotations.
