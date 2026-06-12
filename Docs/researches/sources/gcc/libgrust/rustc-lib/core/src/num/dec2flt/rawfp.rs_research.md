# Research: sources/gcc/libgrust/rustc-lib/core/src/num/dec2flt/rawfp.rs

## Purpose
`dec2flt/rawfp.rs` is the IEEE754 bit-manipulation layer behind `dec2flt`. It abstracts `f32` and `f64` behind a `RawFloat` trait, converts between raw significand/exponent forms and concrete floats, and provides adjacency/rounding helpers for exact conversion algorithms.

## Important APIs/Data Structures
- `struct Unpacked { sig: u64, k: i16 }`: integral-form significand/exponent pair.
- `trait RawFloat`: float-family abstraction with constants, bit conversions, classification, unpacking, `from_int`, and short power-of-ten lookup.
- `impl RawFloat for f32` and `impl RawFloat for f64`.
- Conversion helpers: `fp_to_float`, `round_normal`, `encode_normal`, `encode_subnormal`, `big_to_fp`, `prev_float`, `next_float`.

## Control Flow
- `integer_decode`/`unpack` extract signless integral-form mantissa/exponent from native float bits.
- `fp_to_float` normalizes an `Fp`, adjusts the exponent, and dispatches to normal encoding after round-to-even.
- `round_normal` truncates a 64-bit `Fp` significand to the target float width, handling midpoint and carry-into-next-exponent cases.
- `encode_normal` and `encode_subnormal` rebuild final IEEE754 bit patterns.
- `big_to_fp` approximates a bignum by taking the top 64 bits and rounding by the discarded tail.
- `prev_float` and `next_float` move one representable step, with `next_float` also covering zero/subnormal/overflow-to-infinity.

## Dependencies
- `crate::cmp::Ordering`.
- `crate::convert::{TryFrom, TryInto}` for generic bit-width conversion.
- `crate::fmt::{Debug, LowerExp}`.
- `dec2flt::num`, `dec2flt::table`, `crate::num::diy_float::Fp`.
- `crate::num::FpCategory`.
- `crate::ops::{Add, Div, Mul, Neg}`.

## Integration Points
- `algorithm.rs` depends on this file for all generic float encoding, adjacent-float stepping, and bignum approximation.
- `mod.rs` uses the `RawFloat` trait as the central abstraction allowing shared code for `f32` and `f64`.

## Risks
- The module intentionally only handles positive values internally; sign stripping/reapplication must stay in the parent driver.
- Several functions panic on unsupported inputs (`NaN`, infinity, zero, subnormals in `prev_float`, out-of-range exponent cases).
- Bit-layout assumptions are exact and architecture-sensitive, though limited to supported IEEE754 targets.
- Correctness depends on precise tie-to-even handling in `round_normal` and `big_to_fp`.

## Test/Build Signals
- `debug_assert!` checks compare `from_int` results against `fp_to_float` for sanity.
- The parent module exposes `rawfp` publicly specifically because it has tests.
- The file is internal algorithm support rather than stable public API.
