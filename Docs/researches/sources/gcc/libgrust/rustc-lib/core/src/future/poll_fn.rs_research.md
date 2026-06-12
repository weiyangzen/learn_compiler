# Research: sources/gcc/libgrust/rustc-lib/core/src/future/poll_fn.rs

## Purpose
This file defines `poll_fn`, an unstable helper that turns an `FnMut(&mut Context<'_>) -> Poll<T>` into a `Future`. It is a lightweight adapter for custom polling logic without defining a bespoke future type.

## Important APIs/data structures
- `pub fn poll_fn<T, F>(f: F) -> PollFn<F>`
- `pub struct PollFn<F> { f: F }`
- Impls: `Unpin`, `Debug`, `Future<Output = T>`

## Control flow
- `poll_fn` stores the provided closure in `PollFn`.
- `PollFn::poll` mutably borrows the stored closure and invokes it with the current task `Context`.
- All readiness and wake behavior are delegated to the closure body.

## Dependencies
- `crate::fmt`
- `crate::future::Future`
- `crate::pin::Pin`
- `crate::task::{Context, Poll}`

## Integration points
- Re-exported by `future/mod.rs` under the unstable `future_poll_fn` feature.
- Useful for executor internals or combinator implementations that already naturally express readiness as a closure.

## Risks
- The closure can capture arbitrary state and is responsible for correct waker discipline; this helper adds no safeguards.
- Marking `PollFn<F>` as `Unpin` is fine because it stores `F` by value, but callers still need to ensure any self-referential captured state is not built unsafely elsewhere.

## Test/build signals
- Unstable API with a compact implementation.
- Functional coverage is likely through async behavior tests rather than deep local unit tests.
