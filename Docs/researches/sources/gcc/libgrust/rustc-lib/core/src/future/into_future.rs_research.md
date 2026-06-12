# Research: sources/gcc/libgrust/rustc-lib/core/src/future/into_future.rs

## Purpose
This file defines the unstable `IntoFuture` trait, which generalizes conversion into a future and provides a blanket identity impl for any type already implementing `Future`.

## Important APIs/data structures
- `pub trait IntoFuture`
  - `type Output`
  - `type Future: Future<Output = Self::Output>`
  - `fn into_future(self) -> Self::Future`
- Blanket impl: `impl<F: Future> IntoFuture for F`

## Control flow
- The blanket impl is trivial: `into_future(self)` returns `self`.
- The trait exists to let `.await`-style or builder-style APIs accept either futures or future-convertible values once stabilized more broadly.

## Dependencies
- `use crate::future::Future`

## Integration points
- Re-exported by `future/mod.rs` behind the unstable `into_future` feature.
- Serves as an extension point for types that want custom pre-await conversion semantics.

## Risks
- The trait is unstable, so shape and semantics may still evolve.
- Coherence with `Future` itself must remain clear; the blanket impl means custom impls for actual future types are not possible.

## Test/build signals
- Very small surface area with no internal unsafe code.
- Main validation concern is trait coherence and compiler lowering behavior in features that choose to consult `IntoFuture`.
