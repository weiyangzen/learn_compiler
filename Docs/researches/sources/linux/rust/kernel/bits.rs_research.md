# Research: sources/linux/rust/kernel/bits.rs

## Purpose

This file implements Rust equivalents of Linux bit helper macros for fixed-width unsigned integer types. It provides checked runtime helpers and compile-time assertion helpers for single-bit values and contiguous masks.

## Important APIs/data structures

- `checked_bit_u64`, `checked_bit_u32`, `checked_bit_u16`, and `checked_bit_u8` return `Some(1 << n)` if the shift is in range.
- `bit_u64`, `bit_u32`, `bit_u16`, and `bit_u8` are `const fn` helpers that use `build_assert!` to require an in-range compile-time bit.
- `genmask_checked_*` functions validate inclusive ranges at runtime and return `Option`.
- `genmask_*` const functions require valid inclusive ranges through `build_assert!`.

## Control flow

Two local macros generate the APIs for each integer type. `impl_bit_fn!` emits checked and compile-time single-bit helpers. `impl_genmask_fn!` emits checked and compile-time mask helpers. Mask construction validates `start <= end`, computes high and low bit sentinels, and returns `(high | (high - 1)) & !(low - 1)`.

## Dependencies

The file depends on `crate::prelude::*` for `build_assert!`, `core::ops::RangeInclusive`, and `macros::paste` for generated function names.

## Integration points

The helpers are reusable constants/functions for Rust kernel code that would otherwise use C `BIT()` and `GENMASK()`-style macros. The checked versions are suitable for runtime inputs; the const versions are intended for compile-time known values and integrate with the build assertion machinery.

## Risks

The compile-time helpers rely on inlining and optimization around `build_assert!`; invalid non-constant use can become a build error rather than a graceful runtime error. The range API uses inclusive ranges and must not be confused with Rust's exclusive `Range`. The mask formula assumes `high` and `low` are powers of two produced by the helper functions.

## Test/build signals

There are no local test modules, but each generated function group includes doc examples covering valid masks, full-width masks, out-of-range checked failures, and reversed-range failures.
