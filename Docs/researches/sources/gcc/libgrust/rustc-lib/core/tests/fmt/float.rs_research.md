# Research: sources/gcc/libgrust/rustc-lib/core/tests/fmt/float.rs

## Purpose
This file validates formatting of `f32` and `f64` values across fixed precision, rounding boundaries, scientific notation, uppercase scientific notation, and `Debug` output.

## Important APIs/data structures
- `format!` with `{:.0}`, `{:.1}`, `{:e}`, `{:E}`, and `{:?}` for floats.
- Primitive types `f32` and `f64`.

## Control flow
- `test_format_f64` and `test_format_f32` each compare exact formatted strings for representative rounding and notation cases.
- Assertions cover rounding up, rounding down, half rounding at `0.5`, exponent formatting, and debug rendering.

## Dependencies
- Depends on the formatting machinery in `core::fmt` and primitive float formatting implementations.

## Integration points
- Protects user-visible numeric output used in formatting macros and debugging.
- Complements integer-formatting tests in `fmt/num.rs` and umbrella tests in `fmt/mod.rs`.

## Risks
- Float formatting is sensitive to algorithm changes; exact output differences can surface even when numerically reasonable.
- Coverage is representative and does not include NaN, infinity, locale effects, or very large precision counts.

## Test/build signals
- Exact-string assertions indicate formatting output is treated as stable for these cases.
- Separate coverage for `f32` and `f64` guards against precision-specific regressions.
