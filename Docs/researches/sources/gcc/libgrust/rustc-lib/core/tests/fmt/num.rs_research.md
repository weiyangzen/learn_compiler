# Research: sources/gcc/libgrust/rustc-lib/core/tests/fmt/num.rs

## Purpose
This file validates integer formatting across signed and unsigned types, alternate radices, scientific notation for integers, precision, padding, sign handling, two’s-complement boundary values, and debug-hex formatting for byte strings.

## Important APIs/data structures
- `format!` with `{}`, `{:?}`, `{:b}`, `{:o}`, `{:x}`, `{:X}`, `{:e}`, `{:E}`.
- Width, alignment, alternate form, zero-padding, sign, and precision flags.
- Primitive integer types from `i8` through `i128` and `u8` through `u128`.
- Debug hex formatting with `{:02x?}` and `{:02X?}`.

## Control flow
- `test_format_int` validates baseline formatting across many integer types and radices, including larger numbers and scientific notation.
- `test_format_int_exp_limits` and `test_format_int_exp_precision` stress exponent formatting near min/max bounds, precision expansion, rounding, and huge precision counts.
- `test_format_int_zero`, `test_format_int_flags`, `test_format_int_sign_padding`, and `test_format_int_twos_complement` cover zero cases, flag interactions, sign placement, and minimum signed values.
- `test_format_debug_hex` checks element-wise debug formatting for byte slices with lowercase and uppercase hex.

## Dependencies
- Depends on the integer formatting machinery in `core::fmt`.
- Uses primitive constants such as `i128::MIN`, `u128::MAX`, and standard string repetition.

## Integration points
- Exercises formatting code paths shared by display, debug, and diagnostic output throughout Rust.
- Scientific notation for integers is less commonly used, so these tests help keep that specialized formatting path aligned with float-like expectations where intended.

## Risks
- Exact formatting strings strongly constrain implementation details; even small presentation changes will fail tests.
- Very large precision cases may be expensive and can expose allocation or performance issues, though the tests only assert correctness.
- Boundary-value formatting for minimum signed integers is historically error-prone because naive negation overflows.

## Test/build signals
- Strong golden coverage across many formatting combinations and integer widths.
- Boundary and precision tests indicate this area has enough complexity to warrant direct regression protection.
