# Research: sources/gcc/libgrust/rustc-lib/core/src/num/dec2flt/num.rs

## Purpose
`dec2flt/num.rs` is a small helper layer that adapts the general bignum implementation to the specific needs of decimal-to-float conversion: parsing digits, extracting bit ranges, and comparing truncated tails against half-ULP boundaries.

## Important APIs/Data Structures
- `pub use crate::num::bignum::Big32x40 as Big`
- `compare_with_half_ulp(f: &Big, ones_place: usize) -> Ordering`
- `from_str_unchecked(bytes) -> u64`
- `digits_to_big(integral, fractional) -> Big`
- `to_u64(x: &Big) -> u64`
- `get_bits(x: &Big, start, end) -> u64`

## Control Flow
- `compare_with_half_ulp` inspects the cutoff bit and any lower bits to classify the truncated tail as `<`, `=`, or `>` than 0.5 ULP.
- `from_str_unchecked` multiplies by 10 and adds each ASCII digit without validating bytes or overflow.
- `digits_to_big` builds a `Big` by repeated `mul_small(10)` and `add_small`.
- `to_u64` asserts the bignum fits under 64 bits, then reconstructs the low one or two `u32` digits.
- `get_bits` iterates the requested half-open bit range from high to low into a `u64`.

## Dependencies
- `crate::cmp::Ordering`.
- `crate::num::bignum::Big32x40`.

## Integration Points
- `parse.rs` uses `from_str_unchecked` to decode bounded exponents.
- `mod.rs`, `algorithm.rs`, and `rawfp.rs` rely on these helpers for exact-rounding decisions, quotient extraction, and compact native conversions.

## Risks
- The unchecked parsers assume `parse.rs` has already guaranteed ASCII digits and bounded lengths.
- `to_u64` and `get_bits` panic on violated size assumptions.
- These helpers look simple, but rounding correctness in `dec2flt` depends directly on their exact bit semantics.

## Test/Build Signals
- The module has assertions but no local tests in this file.
- The top comment notes the module name is slightly awkward because `core::num` already exists, which is a maintenance signal more than a runtime one.
- Validation is effectively integration-driven through `dec2flt`.
