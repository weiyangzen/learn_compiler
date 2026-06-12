# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/generator.rs

## Purpose
This file defines the unstable generator trait surface, including the state enum returned when a generator is resumed. It is the core contract behind experimental coroutine/generator support.

## Important APIs/data structures
- `enum GeneratorState<Y, R>`:
  - `Yielded(Y)`
  - `Complete(R)`
- `trait Generator<R = ()>` with associated types `Yield` and `Return`, plus `fn resume(self: Pin<&mut Self>, arg: R)`.
- Blanket impls:
  - `Generator<R> for Pin<&mut G>` where `G: Generator<R>`
  - `Generator<R> for &mut G` where `G: Generator<R> + Unpin`

## Control flow
- A generator starts or resumes execution when `resume` is called.
- Control returns to the caller with `GeneratorState::Yielded` at suspension points and `GeneratorState::Complete` on termination.
- The `Pin<&mut Self>` receiver encodes that self-referential generator state may not be movable while active.
- The blanket impl for `Pin<&mut G>` forwards by reborrowing the pinned inner generator; the `&mut G` impl wraps the mutable reference in `Pin::new` when `Unpin` guarantees movability.

## Dependencies
- `crate::pin::Pin` for pinning semantics.
- `crate::marker::Unpin` for the by-reference convenience impl.
- Compiler lang items `generator` and `generator_state`.

## Integration points
- Intended as the low-level interface for experimental generators and as a building block for async/await lowering.
- Lives in `core::ops`, signaling that generators are treated as another callable/control-flow trait family rather than a container type.

## Risks
- The file is explicitly unstable and semantics may still change.
- Calling `resume` after `Complete` is documented as a programmer error and may panic depending on the implementation.
- Pinning requirements are central; incorrect downstream impls can violate self-referential safety assumptions.

## Test/build signals
- The file contains a complete example using `Pin::new(&mut generator).resume(())`.
- No local unit tests are present; validation primarily comes from compiler feature tests and any async/generator lowering paths that target this trait.
- Unstable feature gates indicate evolving behavior and lower compatibility guarantees.
