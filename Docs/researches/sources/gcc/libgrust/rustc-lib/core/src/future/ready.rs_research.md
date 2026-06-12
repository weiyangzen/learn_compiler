# Research: sources/gcc/libgrust/rustc-lib/core/src/future/ready.rs

## Purpose
This file implements `Ready<T>`, a future that resolves immediately with a stored value, plus the `ready()` constructor. It is the simplest concrete future helper in the module.

## Important APIs/data structures
- `pub struct Ready<T>(Option<T>)`
- `pub fn ready<T>(t: T) -> Ready<T>`
- Impls: `Debug`, `Clone`, `Unpin`, `Future<Output = T>`

## Control flow
- `ready(t)` wraps the value in `Some(t)`.
- `Future::poll` calls `self.0.take()` and returns `Poll::Ready(value)`.
- If polled after completion, it panics with `"Ready polled after completion"`.

## Dependencies
- `crate::future::Future`
- `crate::pin::Pin`
- `crate::task::{Context, Poll}`

## Integration points
- Re-exported by `future/mod.rs` as a stable helper.
- Useful for APIs that need a named `Unpin` ready future rather than an anonymous `async { value }` block.

## Risks
- Double-polling after completion panics, so callers must obey normal future lifecycle expectations.
- The internal `Option<T>` state machine is simple but intentionally single-use.

## Test/build signals
- Stable helper since `1.48.0`.
- The explicit panic message is a strong behavioral signal likely covered by tests around improper polling.
