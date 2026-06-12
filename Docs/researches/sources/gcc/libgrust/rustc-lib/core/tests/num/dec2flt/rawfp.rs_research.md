# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/rawfp.rs

## Purpose
This file tests the low-level raw-floating-point helpers used by decimal-to-float conversion. It focuses on exact bit-level reconstruction, rounding behavior, adjacent-float navigation, and `integer_decode` for both widths.

## Important APIs and Data Structures
The key APIs are `RawFloat::integer_decode`, `fp_to_float`, `round_normal`, `next_float`, and `prev_float`. The `Fp` struct from `core::num::diy_float` is used as the raw significand/exponent input format. `SOME_FLOATS` is a small hand-picked roundtrip sample set.

## Control Flow
`fp_to_float_half_to_even` builds a local converter that checks rounding independence from exponent placement and verifies ties-to-even rules. `integers_to_f64` and `human_f64_roundtrip` confirm straightforward reconstruction from raw values. `rounding_overflow` checks the carry path when rounding overflows the significand. The next group exercises `prev_float` and `next_float` on zero, subnormals, `f64::MAX`, and representative finite values, with some target-specific ignores for historical Emscripten issues. The file ends with detailed `integer_decode` expectations for `f32` and `f64`, including zero, signed zero, infinities, and NaN payload masking.

## Dependencies
Dependencies are `core::num::dec2flt::rawfp`, `core::num::diy_float::Fp`, and the `RawFloat` trait implementation for standard floats.

## Integration Points
This is the lower-level sibling of [`dec2flt/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/mod.rs). It validates primitive helpers that the higher-level parse-to-float path relies on.

## Risks
These tests are highly sensitive to exact IEEE behavior and platform runtime quirks. The ignored Emscripten cases show that neighboring-float behavior has been environment-sensitive before. NaN handling also deliberately ignores the quiet/signalling bit because compiler folding can vary.

## Test/Build Signals
Signals are deterministic runtime assertions with a few `#[cfg_attr(..., ignore)]` guards for known environment issues. Build success requires the private dec2flt and diy-float test support enabled by the root crate.
