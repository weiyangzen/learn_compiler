# Research: sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/strategy/dragon.rs

## Purpose
This file implements the Dragon-family decimal generation strategy using fixed-size big integers. It is the slow-but-complete path for shortest and exact float formatting, and also the fallback when Grisu cannot prove its answer is exact.

## Important APIs/Data Structures
- Precomputed powers:
  - `POW10`, `TWOPOW10`
  - large digit arrays `POW10TO16`, `POW10TO32`, `POW10TO64`, `POW10TO128`, `POW10TO256`
- Helpers:
  - `mul_pow10(&mut Big, usize) -> &mut Big`
  - `div_2pow10(&mut Big, usize) -> &mut Big`
  - `div_rem_upto_16(...) -> (u8, &mut Big)`
- Main algorithms:
  - `format_shortest(&Decoded, &mut [MaybeUninit<u8>]) -> (&[u8], i16)`
  - `format_exact(&Decoded, &mut [MaybeUninit<u8>], limit: i16) -> (&[u8], i16)`
- Uses `Big32x40 as Big` and `Digit32 as Digit` from `num::bignum`.

## Control Flow
- Both entry points assert `Decoded` invariants first.
- `format_shortest`:
  - Estimates decimal exponent `k`.
  - Converts mantissa and bounds into scaled big integers over a common `scale`.
  - Adjusts the initial scaling if the estimated decade is one too small.
  - Generates digits iteratively by comparing against cached `scale`, `2*scale`, `4*scale`, `8*scale`.
  - Stops when “round down” or “round up” conditions prove shortest correctness, then resolves ties with `round_up`.
- `format_exact`:
  - Builds only the exact value `v = mant / scale`.
  - Applies requested last-digit limit by shortening the writable length before rendering to avoid double rounding.
  - Emits digits until either the buffer is filled or the remainder becomes zero.
  - Performs round-half-even logic by comparing the residual remainder to `5 * scale`.
  - May append one extra leading carry digit if rounding increases length and the limit allows it.

## Dependencies
- `crate::num::bignum` for fixed-size big-integer arithmetic.
- `crate::num::flt2dec::estimator::estimate_scaling_factor`.
- `crate::num::flt2dec::{round_up, Decoded, MAX_SIG_DIGITS}`.
- `crate::cmp::Ordering` and `MaybeUninit`.

## Integration Points
- Exported as the canonical fallback for both shortest and exact formatting from Grisu.
- Assumes `Decoded` came from `decoder.rs` and obeys mantissa/bound invariants.
- Returns raw digits/exponent to the formatter assembly layer in [`flt2dec/mod.rs`](../../../../../../../../../../../sources/gcc/libgrust/rustc-lib/core/src/num/flt2dec/mod.rs).

## Risks
- Fixed-size big integers mean the precomputed power tables and scaling choices must stay within capacity; the file comments explicitly justify those limits.
- The shortest-mode stop conditions are mathematically delicate; changing inclusive/exclusive comparisons can break roundtrip guarantees.
- Exact-mode limit handling is designed to avoid double rounding. Naive changes to `len` or carry propagation can silently corrupt fixed-precision formatting.
- Heavy `MaybeUninit` usage during carry extension depends on exact initialization tracking.

## Test/Build Signals
- This file is documented as a near-direct translation of Burger and Dybvig, and correctness is primarily exercised through `coretests::num::flt2dec`.
- Debug assertions cover exponent/mantissa overflow assumptions and digit bounds during generation.
- Because Grisu falls back here, failures can surface both in direct Dragon tests and in any Grisu case that degrades to fallback.
