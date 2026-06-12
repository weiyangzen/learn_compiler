# Research: sources/gcc/libgrust/rustc-lib/core/src/num/wrapping.rs

## Purpose
This file defines `Wrapping<T>`, a transparent newtype that gives integer operations explicit modular semantics. It lets generic code use normal operator syntax while forcing wrapping behavior instead of debug-overflow panics or checked semantics.

## Important APIs/data structures
- `pub struct Wrapping<T>(pub T)`: transparent wrapper around the underlying value.
- Formatting impls: `Debug`, `Display`, `Binary`, `Octal`, `LowerHex`, `UpperHex`.
- Macro-generated operator impls for integer `Wrapping` types:
  - Arithmetic: `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg`
  - Bitwise: `Not`, `BitAnd`, `BitOr`, `BitXor`
  - Shifts: `Shl`, `Shr`, plus `*Assign` variants
- Inherent integer helpers behind `wrapping_int_impl`:
  - Constants `MIN`, `MAX`
  - Bit/rotation/endian helpers mirroring primitive ints
  - `pow`
  - Signed-only helpers: `leading_zeros`, `abs`, `signum`, `is_positive`, `is_negative`
  - Unsigned-only helpers: `leading_zeros`, `is_power_of_two`, `next_power_of_two`
- `shift_max` module: target-width-dependent masks used to bound shift counts.

## Control flow
- All trait impls delegate directly to the underlying primitive’s `wrapping_*` or bitwise method and re-wrap the result.
- Shift impls are split by signed vs unsigned RHS:
  - Unsigned shifts mask the RHS before calling `wrapping_shl`/`wrapping_shr`.
  - Signed shifts interpret negative counts as shifting in the opposite direction.
- Macro families separate common operator impls from signed-only and unsigned-only inherent helpers, then instantiate them for all primitive integer types.
- Reference-friendly operator impls are added through `forward_ref_*` macros so `&Wrapping<T>` works without extra copying boilerplate in user code.

## Dependencies
- `crate::ops` traits for all arithmetic, bitwise, and shift overloads.
- Underlying primitive integer methods like `wrapping_add`, `rotate_left`, `swap_bytes`, `wrapping_pow`, `wrapping_abs`, and `wrapping_next_power_of_two`.
- `crate::fmt` traits for display/format forwarding.
- `shift_max` relies on `target_pointer_width` cfgs for `usize`/`isize`.

## Integration points
- Integrates directly with `core::ops` trait resolution, making `Wrapping<T>` behave like a first-class numeric type in generic operator code.
- Mirrors primitive integer APIs so code can switch between `T` and `Wrapping<T>` with minimal surface mismatch.
- Supports hashing, formatting, and numeric algorithms that intentionally require modular arithmetic semantics.

## Risks
- Some shift impls are intentionally incomplete; several RHS-width combinations remain commented out, so behavior is narrower than the macro structure suggests.
- Negative signed shift counts invert direction, which is non-obvious and easy to overlook when debugging.
- The file mixes stable wrapper behavior with unstable inherent APIs under `wrapping_int_impl`; changes must preserve feature-gate boundaries.
- Because operator impls are macro-generated for many primitives, a single semantic bug propagates widely.

## Test/build signals
- The file uses many embedded doctest examples across the wrapper methods and traits.
- Stability annotations distinguish long-stable operator behavior from unstable helper APIs such as `wrapping_int_impl` and `wrapping_next_power_of_two`.
- There is no dedicated unit-test module here; build confidence depends on doctests, operator-trait users, and primitive integer method coverage elsewhere.
