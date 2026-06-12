# Research: sources/gcc/libgrust/rustc-lib/core/src/future/future.rs

## Purpose
This file defines the core `Future` trait and the two foundational forwarding impls that make `&mut F` and `Pin<P>` futures when their targets are futures. It is the central trait contract behind async/await in `core`.

## Important APIs/data structures
- `pub trait Future { type Output; fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>; }`
- Impls:
  - `Future for &mut F where F: ?Sized + Future + Unpin`
  - `Future for Pin<P> where P: Unpin + DerefMut<Target: Future>`
- Uses `Pin`, `Context`, `Poll`, and `Unpin`.

## Control flow
- The trait itself defines a single polling state machine interface.
- `&mut F` forwarding impl creates `Pin::new(&mut **self)` and calls `F::poll`.
- `Pin<P>` forwarding impl unwraps one pin layer with `Pin::get_mut(self).as_mut().poll(cx)`.
- All real scheduling and wakeup logic is delegated to implementers and executors through the `Context`/`Waker` protocol documented here.

## Dependencies
- `crate::marker::Unpin`
- `crate::ops`
- `crate::pin::Pin`
- `crate::task::{Context, Poll}`

## Integration points
- This trait is the anchor for async lowering, combinators, executors, and all future helper types in sibling modules.
- The forwarding impls let pinned wrapper types and borrowed futures compose without bespoke glue in each caller.
- The trait is marked with `#[lang = "future_trait"]` and `#[lang = "poll"]`, making it compiler-recognized.

## Risks
- The docs explicitly allow panics or hangs when polling after completion, so callers must respect completion semantics.
- `Pin`/`Unpin` invariants are central; incorrect wrapper implementations elsewhere can violate the assumptions this file relies on.
- As a lang-item trait, even small signature or semantic changes have broad compiler and ecosystem impact.

## Test/build signals
- Stable since `1.36.0`, reflecting a mature public contract.
- Heavy documentation explains behavioral rules executors and implementers are expected to satisfy, suggesting conformance is enforced by ecosystem integration tests more than local logic tests.
