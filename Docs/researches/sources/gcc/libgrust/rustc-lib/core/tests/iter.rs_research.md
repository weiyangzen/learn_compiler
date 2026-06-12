# Research: sources/gcc/libgrust/rustc-lib/core/tests/iter.rs

## Purpose
This is the main iterator conformance and regression suite for `core::iter`. It exercises a very broad surface area: comparison helpers, adaptor semantics, size hints, fold and try-fold behavior, fused vs non-fused contracts, range iteration, `Step` trait arithmetic, and algebraic laws for `map` and `flat_map`.

## Important APIs and Data Structures
The file relies on `core::iter::*` and defines several helper iterators to expose edge cases. `Unfuse<I>` and `NonFused<I>` panic if polled after exhaustion, making adaptor misuse visible. `Toggle` alternates between `None` and `Some(())` to test non-fused behavior. `CountClone`, `CycleIter`, and `Mod3` model side effects, non-fused peek behavior, and custom ordering. The suite covers adaptors such as `chain`, `zip`, `step_by`, `filter_map`, `peekable`, `skip`, `take`, `flat_map`, `flatten`, `cycle`, `fuse`, and range types.

## Control Flow
The file is organized as many focused `#[test]` units. Early tests cover iterator ordering and binary adaptors like `chain` and `zip`, including `nth`, `next_back`, and side-effect ordering. Middle sections stress `step_by`, `peekable`, `skip`/`take`, flattening, and generic consumers like `sum`, `product`, `find`, `try_find`, `max`, `min`, and `collect`. Later sections focus on range iterators, inclusive ranges, `TrustedLen`, `Step::{steps_between, forward_checked, backward_checked}`, try-fold/try-rfold equivalence across adaptors, algebraic iterator laws, and partitioning APIs. The closing tests ensure adaptors do not over-poll non-fused iterators after `None`.

## Dependencies
Primary dependencies are `core::iter::*`, `core::cell::Cell`, and `core::convert::TryFrom`. Some tests also use `std` types for `Vec`, `Box`, `String`, `char`, and error traits when the API under test returns owned or fallible values.

## Integration Points
`lib.rs` includes this file as `mod iter;`. The crate root enables many unstable iterator-related features used here, including `iter_advance_by`, `try_find`, `trusted_len`, `step_trait`, `peekable_next_if`, `iter_partition_in_place`, `iter_is_partitioned`, `iter_order_by`, and `is_sorted`.

## Risks
This file is intentionally sensitive to subtle contract changes. Many assertions depend on exact side-effect order, exhaustion state, and size-hint math. There is also target sensitivity around integer widths and long-running behavior under `miri`, which the file partially mitigates with comments and selective reductions. Because so many APIs are covered, a failure here often points to an iterator law or invariant regression rather than a simple value mismatch.

## Test/Build Signals
Signals are numerous `#[test]` functions, plus `#[should_panic]` coverage for invalid `step_by(0)` and panic propagation cases. There are no external scripts, but build success requires the feature-gated iterator APIs enabled in [`lib.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/lib.rs).
