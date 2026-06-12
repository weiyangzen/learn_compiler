# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/traits/double_ended.rs

## Purpose

This file defines `DoubleEndedIterator`, the extension trait for iterators that can yield items from both the front and the back. It also provides the shared default algorithms for reverse traversal and search.

## Important APIs/Data Structures

- `pub trait DoubleEndedIterator: Iterator`
  - Required method: `fn next_back(&mut self) -> Option<Self::Item>`
  - Default methods:
    - `advance_back_by`
    - `nth_back`
    - `try_rfold`
    - `rfold`
    - `rfind`
- Reference forwarding impl:
  - `impl<'a, I: DoubleEndedIterator + ?Sized> DoubleEndedIterator for &'a mut I`

## Control Flow

The trait assumes one logical iterator range shared by both ends. `next` and `next_back` are interchangeable consumers of the same underlying state, and iteration ends when they meet.

Default reverse methods are layered:

- `advance_back_by(n)` repeatedly calls `next_back` up to `n` times and returns either `Ok(())` or the number of successful skips before exhaustion.
- `nth_back(n)` reuses `advance_back_by(n)` and then consumes one more item with `next_back`.
- `try_rfold` is the reverse analogue of `Iterator::try_fold`, repeatedly consuming from the back and short-circuiting via `Try`.
- `rfold` is the infallible version built as a simple reverse accumulation loop.
- `rfind` is expressed in terms of `try_rfold` and `ControlFlow`, stopping on the first matching item from the back.

The forwarding impl for `&mut I` preserves behavior for borrowed double-ended iterators without duplicating logic.

## Dependencies

- `crate::ops::{ControlFlow, Try}`
- Base `Iterator` trait from the sibling module

## Integration Points

- Used by `Iterator::rev()` and by reverse-aware algorithms such as `rposition`.
- Range iterators in `iter/range.rs` and several source iterators in `iter/sources.rs` implement this trait.
- `partition_in_place` in `iterator.rs` depends on a `DoubleEndedIterator<Item = &mut T>` to swap from both ends.

## Risks

- Implementations must keep front and back consumption synchronized over the same underlying range; otherwise reverse folds and mixed `next`/`next_back` usage break.
- Like `Iterator`, post-`None` behavior is not guaranteed to stay `None` unless the type also implements `FusedIterator`.
- `try_rfold` short-circuiting requires the iterator state to remain resumable after early exit.

## Test/Build Signals

- Extensive examples cover mixed front/back consumption, reverse folds, and short-circuiting behavior, which are strong behavioral test signals.
- `advance_back_by` is unstable, indicating active API evolution while the core trait itself remains stable.

