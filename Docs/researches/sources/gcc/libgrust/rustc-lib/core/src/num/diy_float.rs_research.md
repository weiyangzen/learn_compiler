# Research: sources/gcc/libgrust/rustc-lib/core/src/num/diy_float.rs

## Purpose
`diy_float.rs` defines `Fp`, a tiny internal “soft float” representation used by the float-conversion code. It represents numbers as `f * 2^e` with a 64-bit significand and a signed binary exponent, which is easier to manipulate than native `f32`/`f64` during intermediate computations.

## Important APIs/Data Structures
- `pub struct Fp { pub f: u64, pub e: i16 }`
- `mul(&self, other: &Fp) -> Fp`: rounded multiplication using split 32-bit halves.
- `normalize(&self) -> Fp`: left-shifts until the significand’s top bit is set.
- `normalize_to(&self, e: i16) -> Fp`: shifts the significand to a shared exponent.

## Control Flow
- `mul` computes cross-products of the upper/lower 32-bit halves, accumulates them with a rounding bias, and returns a 64-bit significand with exponent adjusted by `+64`.
- `normalize` performs a staged shift sequence (32, 16, 8, 4, 2, 1) to avoid a loop and produce a canonical high-bit-set representation.
- `normalize_to` only allows exponent decreases, asserting that the left shift does not discard any set bits.

## Dependencies
This file is intentionally minimal and has no external imports.

## Integration Points
- `dec2flt/algorithm.rs` uses `Fp` for power-of-ten approximations and Bellerophon arithmetic.
- `dec2flt/rawfp.rs` uses it as the intermediate format for `fp_to_float` and `big_to_fp`.
- The header notes it is also used by `flt2dec` code elsewhere.

## Risks
- Correct rounding in `mul` is fundamental to the fast conversion path.
- `normalize_to` assumes the caller only requests safe left shifts and enforces that with assertions.
- The normalization invariant is critical; downstream code assumes a canonical top-bit-set form.
- The `debug_assert!(f >= (1 >> 63))` check in `normalize` is effectively vacuous because `1 >> 63` is zero, so it does not strongly validate the intended invariant in debug builds.

## Test/Build Signals
- The module is hidden and unstable, exposed only for internal testing.
- Assertions and debug assertions encode representation invariants.
- No local tests appear in this file; validation is expected through float-conversion integration tests.
