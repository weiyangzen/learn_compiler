# Research: sources/gcc/libgrust/rustc-lib/core/tests/cmp.rs

## Purpose
This file verifies core comparison traits and helper functions, including ordering of integers and booleans, `min`/`max` helpers, `Ordering` combinators, custom `PartialEq`, and const usability of `Ordering` methods.

## Important APIs/data structures
- `core::cmp::{self, Ordering}`.
- `cmp`, `min_by`, `max_by`, `min_by_key`, `max_by_key`.
- `Ordering::{Less, Equal, Greater}`, `reverse`, `then`, `then_with`.
- Local `SketchyNum` implementing custom `PartialEq`.

## Control flow
- Early tests assert total ordering across integers, mutable references to integers, and booleans.
- Helper-based tests validate `min_by`/`max_by` and key-based variants using absolute value.
- `Ordering` tests verify reversal, comparison ordering, and left-biased chaining semantics.
- `test_user_defined_eq` demonstrates operator behavior with a nonstandard `PartialEq`.
- `ordering_const` confirms selected `Ordering` methods are legal in const contexts.

## Dependencies
- Depends only on `core::cmp`.

## Integration points
- Covers primitive trait behavior heavily reused by sorting, maps, bounds checking, and generic algorithms.
- The const test signals compile-time use of `Ordering` helper methods in const-evaluable code.

## Risks
- Custom `PartialEq` example intentionally violates strict equality intuition, illustrating that generic code must not assume mathematical equivalence beyond the trait contract.
- Tests cover representative primitives but not floats or custom `Ord` types.

## Test/build signals
- Confirms chaining helpers `then` and `then_with` are left-biased and short-circuit logically.
- Includes compile-time usability checks for `Ordering` methods.
