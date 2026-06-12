# Research: sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/decoder.rs

## Purpose
This file converts a floating-point input into a normalized decimal-printing problem. It extracts sign, finite/non-finite category, mantissa/exponent, and rounding bounds that downstream `flt2dec` strategies use to generate shortest or exact decimal digits.

## Important APIs/Data Structures
- `Decoded` stores finite formatting state:
  - `mant`, `minus`, `plus`: scaled mantissa and asymmetric rounding margins.
  - `exp`: shared base-2 exponent.
  - `inclusive`: whether the interval includes endpoints.
- `FullDecoded` classifies values as `Nan`, `Infinite`, `Zero`, or `Finite(Decoded)`.
- `DecodableFloat` abstracts types that support `RawFloat + Copy` plus `min_pos_norm_value()`.
- `decode<T: DecodableFloat>(v: T) -> (bool, FullDecoded)` is the main entry point.

## Control Flow
- `decode` calls `integer_decode` from `RawFloat` to get `(mant, exp, sign)`, then computes `even` from the mantissa LSB.
- It branches on `v.classify()`:
  - `Nan`, `Infinite`, `Zero` map directly to `FullDecoded` variants.
  - `Subnormal` keeps the decoded exponent and uses symmetric margins `minus = plus = 1`.
  - `Normal` splits again:
    - Minimum positive normal values use widened asymmetric bounds (`mant << 2`, `minus = 1`, `plus = 2`, `exp - 2`) because the predecessor lies in the subnormal range.
    - Other normals use symmetric neighbors (`mant << 1`, `minus = plus = 1`, `exp - 1`).
- The sign output is `sign < 0`, keeping negative zero distinct for formatting decisions.

## Dependencies
- Uses `crate::num::dec2flt::rawfp::RawFloat` for `integer_decode`.
- Uses `crate::num::FpCategory` for classification.
- Concrete implementations exist for `f32` and `f64`.

## Integration Points
- `flt2dec/mod.rs` re-exports `decode`, `Decoded`, `FullDecoded`, and `DecodableFloat`.
- `strategy/dragon.rs` and `strategy/grisu.rs` both assume the invariants produced here: finite `Decoded` values have positive nonzero margins and a shared binary exponent.
- Sign behavior feeds `flt2dec::determine_sign`, especially for `-0.0`.

## Risks
- The minimum-normal special case is easy to get wrong and directly affects shortest-roundtrip correctness at the normal/subnormal boundary.
- The interval semantics depend on parity (`inclusive` for even mantissas), so any mismatch with `RawFloat::integer_decode` would corrupt tie handling.
- Only `f32` and `f64` implement `DecodableFloat`; extending to other float types requires reproducing the same boundary logic.

## Test/Build Signals
- The types derive `Copy`, `Clone`, `Debug`, `PartialEq`, and `Eq`, which supports precise unit tests in `coretests::num::flt2dec`.
- The module is small and deterministic; its main build signal is whether downstream formatting tests maintain roundtrip correctness across subnormal, zero, infinity, and NaN cases.
