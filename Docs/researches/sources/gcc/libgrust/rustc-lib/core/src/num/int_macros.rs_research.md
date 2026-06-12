# Research: sources/gcc/libgrust/rustc-lib/core/src/num/int_macros.rs

## Purpose
This file defines `int_impl!`, the large macro that generates most signed integer inherent methods in `core`. It is the implementation backbone behind `i8`, `i16`, `i32`, `i64`, `i128`, and `isize` in `num/mod.rs`.

## Important APIs/Data Structures
- Macro `int_impl!` emits, per integer type:
  - Associated constants: `MIN`, `MAX`, unstable `BITS`.
  - Parsing: `from_str_radix`.
  - Bit introspection: `count_ones`, `count_zeros`, `leading_zeros`, `trailing_zeros`, `leading_ones`, `trailing_ones`.
  - Bit transforms: `rotate_left`, `rotate_right`, `swap_bytes`, `reverse_bits`, endian conversion helpers.
  - Checked, unchecked, saturating, wrapping, overflowing arithmetic variants.
  - Higher-level signed helpers: `pow`, `div_euclid`, `rem_euclid`, `abs`, `signum`, `is_positive`, `is_negative`, `unsigned_abs`.
  - Byte conversion APIs: `to_be_bytes`, `to_le_bytes`, `to_ne_bytes`, `as_ne_bytes`, `from_be_bytes`, `from_le_bytes`, `from_ne_bytes`.
  - Deprecated compatibility methods: `min_value`, `max_value`.
- The macro is parameterized by concrete signed type, backing unsigned type, bit width, documentation literals, and sample values.

## Control Flow
- There is no single runtime flow; the macro expands into many small inherent methods.
- Arithmetic methods generally dispatch to compiler intrinsics or to related integer operations on the same type, preserving explicit overflow policy:
  - `checked_*` return `Option`.
  - `unchecked_*` are unsafe and assume caller-enforced no-overflow.
  - `saturating_*`, `wrapping_*`, `overflowing_*` encode their respective policies explicitly.
- Parsing delegates to shared `from_str_radix` in `num/mod.rs`.
- Byte conversion methods round-trip through endian-aware integer byte arrays and helper local reader functions synthesized near the end of the macro.

## Dependencies
- Uses `doc_comment!` and shared parsing helpers imported from `num/mod.rs`.
- Depends on `crate::mem`, `ParseIntError`, and primitive integer operations/intrinsics.
- Works in tandem with `uint_macros.rs` for unsigned types, though only signed generation is in this file.

## Integration Points
- Instantiated in [`num/mod.rs`](../../../../../../../../../../sources/gcc/libgrust/rustc-lib/core/src/num/mod.rs) inside each primitive signed integer `impl`.
- `FromStr` implementations in `num/mod.rs` rely on the generated `from_str_radix`.
- Nonzero parsing and generic radix parsing reuse the same shared error machinery and integer methods this macro exposes.

## Risks
- This is a very high blast-radius file: one macro edit changes every signed integer primitive API.
- The macro interleaves behavior, documentation, stability attributes, and examples; accidental divergence between them can create subtle API inconsistencies.
- Unsafe methods like `unchecked_add` and `as_ne_bytes` rely on compiler and caller invariants, so generated code must stay mechanically uniform across widths.
- Edge cases around `MIN`, negation overflow, Euclidean division, and byte-width-specific readers are easy regression points because they differ from unsigned behavior.

## Test/Build Signals
- Strong stability/const-stability annotation density means this file is tightly coupled to compiler feature gating.
- Primitive integer doc tests and core numeric tests provide broad coverage because every signed type is generated from the same macro.
- Build failures here often surface as expansion errors in `num/mod.rs` rather than locally.
