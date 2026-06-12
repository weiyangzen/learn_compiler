# Research: sources/gcc/libgrust/rustc-lib/core/src/future/mod.rs

## Purpose
This module wires together `core`’s future API surface. It re-exports the primary traits and helper future types, and it provides the generator-to-future adapter used by async/await lowering through `from_generator` and `get_context`.

## Important APIs/data structures
- Re-exports:
  - `Future`
  - unstable `IntoFuture`
  - `pending`, `Pending`
  - `ready`, `Ready`
  - unstable `poll_fn`, `PollFn`
- Hidden/internal items:
  - `struct ResumeTy(NonNull<Context<'static>>)`
  - `const fn from_generator<T>(gen: T) -> impl Future<Output = T::Return>`
  - `unsafe fn get_context<'a, 'b>(cx: ResumeTy) -> &'a mut Context<'b>`
- Internal `GenFuture<T>` wrapper inside `from_generator`

## Control flow
- The module itself primarily re-exports sibling modules.
- `from_generator` wraps a generator in an internal `GenFuture`.
- `GenFuture::poll` pins and projects to the underlying generator, converts `&mut Context` into a raw `NonNull` inside `ResumeTy`, resumes the generator, and maps:
  - `GeneratorState::Yielded(())` -> `Poll::Pending`
  - `GeneratorState::Complete(x)` -> `Poll::Ready(x)`
- `get_context` reverses the raw-pointer packaging for `.await` lowering.

## Dependencies
- `crate::ops::{Generator, GeneratorState}`
- `crate::pin::Pin`
- `crate::ptr::NonNull`
- `crate::task::{Context, Poll}`
- Internal sibling modules: `future`, `into_future`, `pending`, `poll_fn`, `ready`

## Integration points
- This is the async lowering bridge between compiler-generated generators and the public `Future` trait.
- `ResumeTy` is a workaround for generator trait limitations and also preserves `Send`/`Sync` derivability for futures.
- Re-exports make this module the normal import site for future helpers.

## Risks
- `from_generator` depends on compiler assumptions about immovability and generator lowering; unsafe field projection and raw context pointer handling must remain aligned with those assumptions.
- `get_context` is unsafe and trusts its caller to provide a valid pointer derived from a live `Context`.
- Any mismatch between compiler-generated async state machines and this adapter would break async execution fundamentally.

## Test/build signals
- Unstable `gen_future` annotations show the generator bridge is compiler-internal and feature-gated.
- Re-exported stable helpers (`ready`, `pending`, `Future`) indicate mixed public/internal responsibilities in one module.
