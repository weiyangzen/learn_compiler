# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/sources.rs

## Purpose

This file implements the canonical iterator source constructors in `core::iter`: infinite repetition, empty iterators, single-value iterators, closure-backed generators, and successor chains. It is the main library surface for creating iterators without defining a custom iterator type elsewhere.

## Important APIs/Data Structures

- Infinite repeaters:
  - `Repeat<A>` and `repeat<T: Clone>(elt: T)`
  - `RepeatWith<F>` and `repeat_with<A, F: FnMut() -> A>(repeater: F)`
- Empty/singleton sources:
  - `Empty<T>` and `const fn empty<T>() -> Empty<T>`
  - `Once<T>` and `once<T>(value: T)`
  - `OnceWith<F>` and `once_with<A, F: FnOnce() -> A>(gen: F)`
- Closure-driven/stateful sources:
  - `FromFn<F>` and `from_fn<T, F: FnMut() -> Option<T>>(f: F)`
  - `Successors<T, F>` and `successors<T, F>(first: Option<T>, succ: F)`
- Trait coverage varies by source:
  - `Repeat`/`RepeatWith`: `Iterator`, `FusedIterator`, `TrustedLen`, and `Repeat` also implements `DoubleEndedIterator`
  - `Empty`, `Once`, `OnceWith`: `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`
  - `FromFn`: only `Iterator` and `Debug`, intentionally conservative
  - `Successors`: `Iterator`, `FusedIterator`, `Debug`

## Control Flow

Each source has minimal state and straightforward `next` logic:

- `Repeat` clones a stored element every time and never terminates; `size_hint` returns `(usize::MAX, None)`.
- `RepeatWith` repeatedly invokes a stored `FnMut` closure and also reports an unbounded size.
- `Empty` always returns `None`, has exact size `0`, and uses `PhantomData<T>` so it carries type information with no value.
- `Once` delegates all iteration behavior to `crate::option::IntoIter<T>` built from `Some(value)`.
- `OnceWith` stores `Option<F>` and calls `take()` so the generator runs at most once.
- `FromFn` delegates `next` directly to the stored closure and intentionally does not promise fused or exact-size semantics.
- `Successors` stores `next: Option<T>` plus a successor closure. `next()` takes the current value, computes and stores its successor from a shared reference, then yields the old value.

## Dependencies

- Core modules: `crate::fmt`, `crate::marker`
- Iterator marker traits from nearby modules: `FusedIterator`, `TrustedLen`
- Other iterator traits/types implicitly used from `core::iter`: `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`
- `crate::option::IntoIter<T>` for `Once<T>`
- `marker::PhantomData` for `Empty<T>`

## Integration Points

- These constructors are the entry points used by many higher-level iterator adapters in `iter/traits/iterator.rs`.
- `Once` and `OnceWith` are explicitly documented as useful for `Iterator::chain`.
- `FromFn` and `Successors` provide a lightweight way to model custom state machines without defining bespoke structs elsewhere in the crate graph.
- Their marker-trait impls feed optimization and specialization decisions in iterator consumers.

## Risks

- Infinite sources (`Repeat`, `RepeatWith`) are easy to misuse unless bounded by adapters like `take`.
- `Repeat` requires `Clone`; expensive clones can turn simple-looking iteration into hidden cost.
- `FromFn` deliberately refuses `FusedIterator` and custom `size_hint`, so consumers must not assume stable post-`None` behavior or accurate length bounds.
- `Successors` computes each next item from a reference to the previous item, so large `T` values may still be costly to move every iteration.
- `TrustedLen` on infinite iterators depends on consumers respecting the `(usize::MAX, None)` convention rather than assuming a finite exact upper bound.

## Test/Build Signals

- The file is heavily documented with runnable examples for each constructor, which is a strong doc-test signal.
- `empty` is `const` and `rustc_const_stable`, showing compile-time usability is part of its contract.
- Stability annotations track staged API rollout: older constructors are stable, while `TrustedLen` impls remain unstable.

