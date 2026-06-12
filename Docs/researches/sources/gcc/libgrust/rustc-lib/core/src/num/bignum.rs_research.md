# Research: sources/gcc/libgrust/rustc-lib/core/src/num/bignum.rs

## Purpose
`bignum.rs` implements fixed-capacity, stack-allocated arbitrary-precision integers for float parsing/formatting code. The main exported type here, `Big32x40`, provides enough precision for `dec2flt` without heap allocation.

## Important APIs/Data Structures
- `trait FullOps`: per-digit full-width arithmetic hooks (`full_add`, `full_mul`, `full_mul_add`, `full_div_rem`).
- `define_bignum!` macro: generates concrete bignum types and their arithmetic implementations.
- `pub struct Big32x40 { size, base }`: 40 `u32` digits, up to 1280 bits.
- Core methods: `from_small`, `from_u64`, `digits`, `get_bit`, `is_zero`, `bit_length`, `add`, `add_small`, `sub`, `mul_small`, `mul_pow2`, `mul_pow5`, `mul_digits`, `div_rem_small`, `div_rem`.
- `pub mod tests`: exposes a smaller `Big8x3` only for testing/coretests.

## Control Flow
- Arithmetic is in-place and mutating; methods return `&mut Self` for chaining.
- `FullOps` implementations use overflow-aware intrinsics or widened integer types to compute carry/borrow results safely.
- `mul_pow2` performs digit shifts first, then intra-digit bit shifts.
- `mul_pow5` uses a small precomputed `SMALL_POW5` table to batch repeated multiplication.
- `div_rem` uses a slow base-2 long division loop over bits, updating quotient and remainder manually.
- Ordering/debug/clone impls are macro-generated around the fixed buffer layout.

## Dependencies
- `crate::intrinsics` for arithmetic overflow helpers.
- `crate::mem::size_of` in `mul_pow5`.
- `crate::cmp`, `crate::fmt`, `crate::clone` in generated impls.

## Integration Points
- `dec2flt::num` re-exports `Big32x40` as `Big`.
- `dec2flt::algorithm` and `dec2flt::rawfp` depend on its bit extraction, multiplication by powers, and division behavior.
- The design explicitly targets float conversion workloads rather than a general-purpose big integer API.

## Risks
- Capacity is fixed. If callers exceed the expected intermediate size, operations panic instead of growing dynamically.
- Cloning large stack-backed values is cheap relative to heap allocation but still nontrivial; the file warns against reckless copying.
- `div_rem` is intentionally slow and could dominate fallback parsing paths.
- Several methods rely on assertions (`other > 0`, nonzero divisors, no overflow into unused digits).

## Test/Build Signals
- The module is `#![doc(hidden)]` and unstable, exposed only for internal tests.
- Numerous `assert!`/`debug_assert!` calls encode arithmetic invariants.
- The top comment states `Big32x40` is intended to cover all finite `f64` round-tripping cases.
- The generated `tests` submodule indicates targeted arithmetic verification exists outside this file.
