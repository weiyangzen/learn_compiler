# Research: sources/gcc/libgrust/rustc-lib/core/src/future/pending.rs

## Purpose
This file implements `Pending<T>`, a future that never resolves, plus the `pending()` constructor. It provides a standard inert future for testing, placeholders, and control-flow composition.

## Important APIs/data structures
- `pub struct Pending<T> { _data: PhantomData<T> }`
- `pub fn pending<T>() -> Pending<T>`
- Impls: `Future<Output = T>`, `Unpin`, `Debug`, `Clone`

## Control flow
- `pending()` constructs `Pending` with only phantom state.
- `Future::poll` ignores its context and always returns `Poll::Pending`.
- `Clone` returns a fresh `pending()` future.
- `Debug` renders as `Pending`.

## Dependencies
- `crate::fmt`
- `crate::future::Future`
- `crate::marker::PhantomData`
- `crate::pin::Pin`
- `crate::task::{Context, Poll}`

## Integration points
- Re-exported by `future/mod.rs` as part of the stable helper API.
- Useful in async combinators and tests where a branch must intentionally never complete.

## Risks
- As with any permanently pending future, accidental use in production control flow can deadlock higher-level logic.
- It never registers or wakes a waker, which is correct for "never completes" semantics but can surprise code expecting activity.

## Test/build signals
- Small, deterministic implementation with stable API since `1.48.0`.
- Doctest example shows intended use under `async fn`.
