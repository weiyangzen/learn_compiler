# Research: sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/estimator.rs

## Purpose
This file provides a cheap exponent estimate used by decimal digit generators. Its job is not exact conversion; it narrows the decimal scaling factor to one of two adjacent candidates so the formatting algorithms can avoid expensive full-precision searches.

## Important APIs/Data Structures
- `estimate_scaling_factor(mant: u64, exp: i16) -> i16` is the only API.
- No custom structs or enums are defined here.

## Control Flow
- It derives `nbits` from `mant` using `leading_zeros`, relying on `mant > 0`.
- It approximates `log10(mant * 2^exp)` using fixed-point multiplication by `floor(2^32 * log10(2)) = 1292913986`.
- The right shift by 32 produces an underestimating integer approximation `k_0` such that the true decimal exponent is either `k_0` or `k_0 + 1`.

## Dependencies
- Depends only on integer bit operations from `u64` and primitive casts.

## Integration Points
- `strategy/dragon.rs` uses it to seed both shortest and exact decimal scaling.
- A bad estimate does not necessarily break formatting, but it changes the fixup path and performance profile in both algorithms.

## Risks
- `mant - 1` assumes callers never pass zero. That precondition is enforced by downstream assertions, not locally.
- The routine intentionally underestimates; callers must still perform fixup checks or they can emit a wrong leading digit/exponent.
- The constant is baked in; accidental modification would subtly affect both correctness proofs and performance.

## Test/Build Signals
- This helper is implicitly validated by `flt2dec` formatting tests rather than by standalone behavior.
- Its minimal surface area means regressions will usually appear as off-by-one exponent failures in Dragon exact/shortest paths.
