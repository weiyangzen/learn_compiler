# Research: sources/gcc/libgrust/rustc-lib/core/src/iter/range.rs

## Purpose

This file provides the `core::iter` range machinery for stepwise iteration. Its main job is defining the unsafe `Step` contract and using that contract to implement iteration over `ops::Range`, `ops::RangeFrom`, and `ops::RangeInclusive`. It is the bridge between ordered scalar-like values and the generic iterator traits exported from `core::iter`.

## Important APIs/Data Structures

- `unsafe trait Step: Clone + PartialOrd + Sized`
  - Core methods are `steps_between`, `forward_checked`, `backward_checked`.
  - Default convenience/unsafe methods are `forward`, `backward`, `forward_unchecked`, `backward_unchecked`.
- Macro helpers:
  - `step_identical_methods!` generates common arithmetic stepping behavior.
  - `step_integer_impls!` specializes `Step` for integer widths relative to `usize`.
  - `range_exact_iter_impl!` and `range_incl_exact_iter_impl!` add `ExactSizeIterator` impls where representable.
- `Step` impls exist for integer primitives and `char`.
- Iterator impls:
  - `impl<A: Step> Iterator for ops::Range<A>`
  - `impl<A: Step> DoubleEndedIterator for ops::Range<A>`
  - `impl<A: Step> Iterator for ops::RangeFrom<A>`
  - `impl<A: Step> Iterator for ops::RangeInclusive<A>`
  - `impl<A: Step> DoubleEndedIterator for ops::RangeInclusive<A>`
- Marker trait impls:
  - `TrustedLen` for `Range`, `RangeFrom`, `RangeInclusive`
  - `FusedIterator` for the same range families

## Control Flow

`Step` is the root contract. Consumers first ask `steps_between` for size information and use checked or unchecked stepping to advance endpoints. `Range<A>::next` and `next_back` compare `start` and `end`, then mutate the corresponding bound with `Step::forward_unchecked` or `Step::backward_unchecked` after proving the precondition. `nth`/`nth_back` use checked stepping first and collapse the range to empty when the requested index is out of bounds.

`RangeInclusive<A>` adds an `exhausted` state managed indirectly through `is_empty()`. Its `next`, `next_back`, `nth`, `nth_back`, `try_fold`, and `try_rfold` handle the one-element terminal case explicitly: when `start == end`, the element is yielded once and the iterator marks itself exhausted. `size_hint` uses `steps_between` plus one, saturating or dropping the upper bound when necessary.

The integer `Step` impls branch by target pointer width so `usize` conversions stay valid. Signed narrow types use wrapping arithmetic plus monotonicity checks to detect overflow. The `char` impl skips the surrogate range by adding or subtracting `0x800` when crossing `0xD800..0xE000`.

## Dependencies

- Internal modules: `crate::char`, `crate::convert::TryFrom`, `crate::mem`, `crate::ops`, `crate::ops::Try`
- Iterator traits from sibling modules: `FusedIterator`, `TrustedLen`
- Concrete range types from `crate::ops`: `Range`, `RangeFrom`, `RangeInclusive`
- Arithmetic traits: `Add`, `Sub`

## Integration Points

- Supplies the stepping semantics used by language-level range syntax once lowered to `core::ops` range types.
- Relies on the iterator trait stack from `iter/traits/*.rs`, especially `Iterator`, `DoubleEndedIterator`, and `ExactSizeIterator`.
- The `TrustedLen` safety of ranges depends directly on `Step` implementations obeying their invariants.
- `char` range support integrates Unicode scalar validity rules into otherwise generic range iteration.

## Risks

- `Step` is unsafe because incorrect implementations can invalidate `TrustedLen` assumptions and unsafe consumers of iterator lengths.
- `forward_unchecked`/`backward_unchecked` are UB on overflow; range impls must guard them correctly.
- The file documents known legacy inaccuracies for some `ExactSizeIterator` impls on narrower pointer-width targets; those remain for compatibility.
- `RangeFrom<A>` is marked `TrustedLen` even though its `size_hint` is `(usize::MAX, None)`; consumers must honor the trait rule that `None` here means “actual length exceeds `usize`”.
- `char` stepping has edge-case complexity around surrogate skipping and scalar upper bounds.

## Test/Build Signals

- Heavy use of `#[stable]` and `#[unstable]` attributes indicates this file defines public `core` behavior with long compatibility tails.
- Pointer-width `#[cfg(target_pointer_width = ...)]` branches are a build signal that behavior must compile correctly across 16/32/64-bit targets.
- Inline docs describe overflow behavior, surrogate handling, and exact-size caveats, which act as executable contract signals for future maintainers.

