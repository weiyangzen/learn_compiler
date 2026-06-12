# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/nan.rs

## Purpose
Provides a focused regression test for formatting `f64::NAN`, ensuring all common textual formatters produce the canonical `"NaN"` string.

## Important APIs/data structures
- `core::f64::NAN`
- `format!` with default, lower-exponent (`{:e}`), and upper-exponent (`{:E}`) formatting.
- Local string baseline from `"NaN".to_string()`.

## Control flow
The single `#[test]` function constructs the expected string once, then performs three equality assertions against the output of separate formatting modes.

## Dependencies
- Depends on `core::f64`.
- Uses allocation-backed string creation and formatting in the test runtime.

## Integration points
- Included by `core/tests/num/mod.rs` through `mod nan;`.
- Acts as a narrow supplement to the broader numeric formatting coverage in the parent module.

## Risks
- Very small surface area: if formatter behavior changes in ways not covered by these three formats, this file will not catch it.
- Assumes canonical `NaN` spelling is stable across the formatting implementation.

## Test/build signals
- Contains one direct unit test.
- Successful execution signals that `Display` and scientific formatters for `f64::NAN` remain aligned.
