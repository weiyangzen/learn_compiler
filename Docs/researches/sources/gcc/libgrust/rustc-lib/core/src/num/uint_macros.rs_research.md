# Research: sources/gcc/libgrust/rustc-lib/core/src/num/uint_macros.rs

## Purpose
This file defines the `uint_impl!` macro that supplies the shared inherent API for Rust unsigned integer primitives. It centralizes associated constants, parsing, bit introspection, endian conversion, checked/saturating/wrapping/overflowing arithmetic, power-of-two helpers, exponentiation, and byte-array conversion methods so each unsigned primitive gets the same surface area and semantics.

## Important APIs/data structures
- `macro_rules! uint_impl`: the single expansion point for unsigned primitive methods.
- Associated constants: `MIN`, `MAX`, unstable `BITS`.
- Parsing/representation: `from_str_radix`, `to_be_bytes`, `to_le_bytes`, `to_ne_bytes`, `as_ne_bytes`, `from_be_bytes`, `from_le_bytes`, `from_ne_bytes`.
- Bit operations: `count_ones`, `count_zeros`, `leading_zeros`, `trailing_zeros`, `leading_ones`, `trailing_ones`, `rotate_left`, `rotate_right`, `swap_bytes`, `reverse_bits`.
- Arithmetic families:
  - Checked: `checked_*`
  - Unsafe unchecked: `unchecked_add/sub/mul`
  - Saturating: `saturating_*`
  - Wrapping: `wrapping_*`
  - Overflow-reporting: `overflowing_*`
  - Plain ops helpers: `pow`, `div_euclid`, `rem_euclid`
- Power-of-two helpers: `is_power_of_two`, `next_power_of_two`, `checked_next_power_of_two`, `wrapping_next_power_of_two`.
- Internal helper: `one_less_than_next_power_of_two`.

## Control flow
- Most public methods are thin wrappers over intrinsics or over other arithmetic families.
- Checked methods call the corresponding `overflowing_*` helper and convert the overflow flag into `Option`.
- Saturating methods use intrinsics where available, otherwise fall back to checked arithmetic plus `MAX`.
- Wrapping and overflowing exponentiation both use exponentiation by squaring in a loop, with the checked/wrapping/overflowing variant deciding how failure is propagated.
- Endian conversion methods funnel through `to_be`/`to_le` and `from_be`/`from_le`, with native-endian byte conversion implemented by `mem::transmute`.
- `next_power_of_two` first computes a saturated bit mask with `ctlz_nonzero`, then adds one; the checked and wrapping variants differ only in how they handle the final addition.

## Dependencies
- Compiler intrinsics for population count, leading/trailing zeros, rotate, overflow-aware arithmetic, saturating arithmetic, unchecked arithmetic, and unchecked shifts.
- `mem::transmute` for native-endian byte-array conversion.
- Parsing helpers such as `from_str_radix` and `ParseIntError`, provided outside this file.
- Macro utilities such as `doc_comment!`, `try_opt!`, and `unlikely!`, also defined elsewhere in core.

## Integration points
- Expands into inherent impls for unsigned primitive types in the numeric core implementation.
- Establishes the semantics that `Wrapping<T>` and operator-trait implementations rely on indirectly through methods like `wrapping_add`, `overflowing_mul`, and endian helpers.
- Exposes lang-adjacent primitive APIs consumed broadly by std/core users, slice parsing code, hashing code, serialization code, and compiler-generated method resolution.

## Risks
- Heavy macro expansion makes behavior changes global across all unsigned primitive types.
- Unsafe unchecked arithmetic and `transmute` paths depend on strict invariants; mistakes would be UB rather than ordinary panics.
- Several methods deliberately differ on failure mode: `checked_*` return `None`, `overflowing_*` return flags, `wrapping_*` mask/roll over, and plain operations may panic under overflow checks. Regressions here would be subtle and ecosystem-wide.
- Endianness branches and target-width assumptions must stay correct across architectures.

## Test/build signals
- The file embeds extensive doctest examples inside generated docs for nearly every method family.
- Stability and const-stability attributes are dense, which signals this file is part of the public primitive API contract and tightly coupled to rustc feature gating.
- There are no inline unit tests in this file; confidence comes from doc examples, compiler intrinsic correctness, and broad downstream build coverage of primitive integer behavior.
