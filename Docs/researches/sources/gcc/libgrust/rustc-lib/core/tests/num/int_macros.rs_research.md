# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/int_macros.rs

## Purpose
This file defines the shared macro that generates the signed-integer regression suite for multiple widths. It centralizes common checks so `i8`, `i16`, `i32`, and `i64` can all reuse the same behavior contract.

## Important APIs and Data Structures
The main item is `macro_rules! int_module`. For a given integer type and core module name, it generates a `tests` module importing bitwise operator traits, the corresponding `core::<type>::*` constants and methods, and `crate::num` helpers such as `num::test_num`.

## Control Flow
Macro expansion produces a large set of `#[test]` functions. These cover overflow identities (`MIN + MAX + 1 == 0`), shared numeric helpers, `rem_euclid`, `abs`, sign predicates, bitwise operators, bit counting, leading/trailing ones, rotates, byte swapping, endian round-trips, checked division, saturating abs/neg, string parsing, `from_str_radix`, and the family of `pow` variants (`wrapping`, `checked`, `overflowing`, `saturating`) for both positive and negative bases.

## Dependencies
Generated code depends on `core::ops::{BitAnd, BitOr, BitXor, Not, Shl, Shr}`, `core::<type>::*`, and `crate::num::test_num`. The consuming files are the width-specific modules that invoke the macro.

## Integration Points
This macro is the implementation source behind [`i8.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/i8.rs), [`i16.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/i16.rs), [`i32.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/i32.rs), and [`i64.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/i64.rs).

## Risks
Centralization is useful, but it also means one macro bug affects every signed-width test file. A notable detail is that `test_signed_checked_div` hard-codes `isize::MIN.checked_div(-1)` rather than `$T::MIN.checked_div(-1)`, so that specific assertion is not actually width-parameterized. More generally, generic coverage can miss width-specific quirks unless individual instantiation files add targeted tests.

## Test/Build Signals
This file has no direct runtime tests until another module expands the macro. The signal here is indirect: successful macro expansion plus passing generated tests across each consuming width.
