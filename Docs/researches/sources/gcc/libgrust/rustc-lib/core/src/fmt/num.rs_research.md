# Research: sources/gcc/libgrust/rustc-lib/core/src/fmt/num.rs

## Purpose
This file implements integer formatting traits for primitive integers: radix-based formatting (`Binary`, `Octal`, `LowerHex`, `UpperHex`), decimal `Display`, `Debug` forwarding, and scientific notation for integers (`LowerExp`, `UpperExp`). It is the integer-specific formatting backend for `fmt`.

## Important APIs/data structures
- Internal traits:
  - `DisplayInt`
  - `GenericRadix`
- Radix marker structs:
  - `Binary`
  - `Octal`
  - `LowerHex`
  - `UpperHex`
- Macros:
  - `impl_int!`, `impl_uint!`
  - `radix!`
  - `int_base!`, `integer!`
  - `debug!`
  - `impl_Display!`
  - `impl_Exp!`
- Lookup/static data:
  - `DEC_DIGITS_LUT` for two-digit decimal expansion
- Specialized helpers:
  - `parse_u64_into`
  - `fmt_u128`
  - `udiv_1e19`

## Control flow
- Radix formatting uses `GenericRadix::fmt_int`, repeatedly dividing by the radix and writing digits backward into a fixed buffer.
- Signed values in non-decimal bases are formatted as two’s complement by arithmetic on the signed type cast to unsigned.
- Decimal `Display` implementations use chunked lookup-table expansion for speed, consuming 4 or 2 digits at a time.
- Integer exponential formatting strips trailing zeros, adjusts precision with rounding when necessary, then constructs mantissa and exponent parts for `flt2dec::Formatted`.
- Target-dependent submodules choose `u32`- or `u64`-based implementations for many integer types to balance code size and performance.
- `u128` gets its own specialized decimal path that splits into up to three base-`10^19` chunks.

## Dependencies
- `crate::fmt`
- `crate::mem::MaybeUninit`
- `crate::num::flt2dec`
- `crate::ops::{Div, Rem, Sub}`
- `crate::ptr`, `crate::slice`, `crate::str`

## Integration points
- Supplies primitive integer impls for the traits declared in `fmt/mod.rs`.
- Uses `Formatter::pad_integral` and `Formatter::pad_formatted_parts` for shared width/alignment/sign behavior.
- `flt2dec::Part` is reused even for integer exponential formatting, keeping the rendering path shared with floats.

## Risks
- The file uses substantial unsafe pointer arithmetic and `MaybeUninit` buffer handling for speed; off-by-one errors would be serious.
- Signed negative handling via two’s-complement transformations is subtle and must stay consistent across all generated impls.
- Target-conditional code paths mean some formatting logic is architecture-specific and may receive less uniform coverage.
- The specialized `u128` division routine is performance-oriented and nontrivial, so regressions there could affect correctness on large values.

## Test/build signals
- Stable primitive trait impls indicate broad downstream dependence.
- Comments emphasize code size and performance tradeoffs, especially for `wasm32` and pointer-width-specific builds.
- The macro-driven implementation style suggests correctness is validated through broad formatting test matrices rather than per-function unit tests.
