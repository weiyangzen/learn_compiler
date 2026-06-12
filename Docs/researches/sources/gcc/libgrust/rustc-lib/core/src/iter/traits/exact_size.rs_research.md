# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/traits/exact_size.rs

## Purpose

This file defines `ExactSizeIterator`, the trait for iterators that know their exact remaining length. It provides the standard `len` and `is_empty` behavior used throughout `core::iter`.

## Important APIs/Data Structures

- `pub trait ExactSizeIterator: Iterator`
  - Default `fn len(&self) -> usize`
  - Unstable convenience method `fn is_empty(&self) -> bool`
- Borrowed forwarding impl:
  - `impl<I: ExactSizeIterator + ?Sized> ExactSizeIterator for &mut I`

## Control Flow

The default `len` implementation reads `self.size_hint()`, asserts that the upper bound equals the lower bound, and returns the lower bound. That turns the `Iterator::size_hint` contract into a checked runtime invariant for all `ExactSizeIterator` implementations.

`is_empty` is then layered on `len() == 0`. The `&mut I` impl forwards both methods through the mutable reference to preserve exact-size behavior for borrowed iterators.

## Dependencies

- Base `Iterator` trait and its `size_hint` method

## Integration Points

- Range and singleton iterators in other listed files implement this trait.
- `Iterator::rposition` requires both `ExactSizeIterator` and `DoubleEndedIterator`.
- Consumers often use `len()` for capacity planning, bounds reasoning, and reverse indexing.

## Risks

- The trait depends on `size_hint` being exact; incorrect implementations can cause logic bugs or assertions.
- The file explicitly uses `assert_eq!` rather than `debug_assert!`, so broken downstream impls fail in all builds, not only debug configurations.
- Not every finite iterator can soundly implement this trait because lengths must fit in `usize`.

## Test/Build Signals

- Inline examples show both primitive ranges and a custom iterator implementation path, providing direct doc-test intent.
- `exact_size_is_empty` remains unstable, which signals the extension surface is still evolving even though `len` is stable.

