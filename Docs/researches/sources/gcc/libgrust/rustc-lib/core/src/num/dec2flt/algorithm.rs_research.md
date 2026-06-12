# Research: sources/gcc/libgrust/rustc-lib/core/src/num/dec2flt/algorithm.rs

## Purpose
`algorithm.rs` contains the actual decimal-to-float conversion algorithms used by `dec2flt`: a fast machine-sized path, the `Bellerophon` approximation path, iterative `Algorithm R` correction, and the general fallback `Algorithm M` for hard cases including overflow/underflow/subnormals.

## Important APIs/Data Structures
- `fast_path<T: RawFloat>`: attempts small exact/inexact conversions with native floats and short power tables.
- `bellerophon<T: RawFloat>`: approximate `f * 10^e` using `Fp` math and correct only near halfway cases.
- `algorithm_m<T: RawFloat>`: ratio-based fallback that handles wide dynamic range.
- Internal helpers: `power_of_ten`, `algorithm_r`, `make_ratio`, `quick_start`, `underflow`, `round_by_remainder`.
- `fpu_precision` submodule: architecture-specific precision control for x87 without SSE2.

## Control Flow
- `fast_path` rejects inputs with too many digits, too-large exponent magnitude, or significands beyond `T::MAX_SIG`; otherwise it computes with native float multiplication/division by precomputed powers of ten.
- `bellerophon` converts the integer significand into an `Fp`, multiplies by an approximate power of ten, then decides whether the low bits are close enough to a midpoint to require `algorithm_r`.
- `algorithm_r` repeatedly compares the approximation against the exact ratio and steps one ULP at a time with `prev_float`/`next_float`.
- `algorithm_m` constructs exact numerator/denominator bignums, adjusts them toward an in-range significand, detects overflow/underflow boundaries, then rounds from quotient and remainder.
- `quick_start` uses bignum bit lengths to skip many `Algorithm M` iterations before exact division starts.

## Dependencies
- `crate::cmp::{min, Ordering}`.
- `dec2flt::num::{self, Big}` for integer/bignum helpers.
- `dec2flt::rawfp` for float encoding and adjacent-float navigation.
- `dec2flt::table` for power-of-ten approximations.
- `crate::num::diy_float::Fp`.
- `crate::mem::size_of` and inline assembly on old x86 paths.

## Integration Points
- Called only from `dec2flt::convert`.
- Generic over `RawFloat`, so the same logic services both `f32` and `f64`.
- Uses `Big32x40`-backed arithmetic and `rawfp` encoding to bridge between exact decimal state and IEEE754 outputs.

## Risks
- The code is numerically delicate; midpoint handling and subnormal transitions are easy regression points.
- The x87 control-word path mutates process-global FPU precision state during the operation, though it restores it with RAII.
- `Algorithm M` is intentionally very slow and only acceptable as a fallback.
- Multiple assertions guard “should never happen” conditions; a panic here is treated by the parent module as a correctness bug.

## Test/Build Signals
- `#[cfg(any(not(target_arch = "x86"), target_feature = "sse2"))]` and the complementary x87 branch show architecture-specific behavior.
- Comments explicitly call out `tiny-pow10` as a regression-sensitive test case.
- The module relies on numerous `assert!` and exact-rounding invariants.
- It is internal implementation code; direct tests are expected through the `dec2flt` integration path rather than a public API contract.
