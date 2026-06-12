# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/mod.rs

## Purpose
Acts as the umbrella test module for numeric behavior in `core`, combining helper macros, shared test utilities, and a very large matrix of parsing, formatting, conversion, and floating-point edge-case tests. It defines the shared harness used by sibling integer-specific modules and directly validates generic numeric APIs such as `FromStr`, `TryFrom`, and formatting of `NaN`.

## Important APIs/data structures
- `test_num<T>(ten, two)`: generic helper that checks operator trait methods (`add`, `sub`, `mul`, `div`, `rem`) against operator syntax.
- `test_parse<T>(num_str, expected)`: helper that parses integers and compares `ParseIntError.kind()` against an expected `IntErrorKind`.
- `cfg_block!`: macro for applying the same `cfg` attribute to a block of items.
- `assume_usize_width!`: macro that emits a `compile_error!` if pointer width is outside 16/32/64 bits, then exposes width-dependent tests.
- `test_impl_from!`, `test_impl_try_from_always_ok!`, `test_impl_try_from_signed_to_unsigned_upper_ok!`, `test_impl_try_from_unsigned_to_signed_upper_err!`, `test_impl_try_from_same_sign_err!`, `test_impl_try_from_signed_to_unsigned_err!`, `test_float!`: macro families that expand into large conversion and float-behavior test suites.
- Imported types: `IntErrorKind`, `ParseIntError`, `TryFromIntError`, `Option`, and standard arithmetic traits.

## Control flow
The file first declares subordinate modules (`i8/i16/i32/i64`, `u8/u16/u32/u64`, `nan`, `bignum`, `dec2flt`, `flt2dec`) and then builds shared helpers used across those modules. The direct tests start with parsing regressions (`from_str_issue7588`, overflow, invalid input, empty input, leading plus, infallible `TryFromIntError`). After that, the bulk of control flow is macro expansion: conversion tests are generated for widening `From` impls, then for `TryFrom` cases that must succeed or fail depending on sign, size, and pointer width. Width-specific branches are guarded through `cfg_block!` nested inside `assume_usize_width!`. The tail end of the file shifts into floating-point and formatting validation, including the local `test_nan`.

## Dependencies
- Depends on `core` numeric, formatting, conversion, and operator APIs.
- Depends on sibling test modules via `mod` declarations and `#[macro_use]` imports for `int_macros` and `uint_macros`.
- Uses `std`-adjacent facilities indirectly in formatting assertions such as `format!` and `to_string()`, which are available in the test environment.
- Relies on compile-time target configuration such as `target_pointer_width`.

## Integration points
- Serves as the central coordinator for per-type numeric tests in `core/tests/num`.
- Shares `test_num` with unsigned integer macro-generated suites in `uint_macros.rs`.
- Imports `nan.rs` as a dedicated submodule even though it contains a narrow formatting test.
- Encodes expectations that downstream `core` numeric trait impls, parser implementations, and platform-dependent integer conversions must preserve.

## Risks
- The pointer-width assumptions are explicit; support for non-16/32/64-bit targets would break compilation until the test matrix is updated.
- Macro-heavy generation makes omissions or accidental asymmetry harder to notice during review.
- Some tests lock in implementation details of conversion boundaries and parse error kinds; internal refactors that change classification semantics can cause wide regressions.
- Formatting and float tests can be sensitive to compiler or platform behavior if intrinsic handling changes.

## Test/build signals
- This is itself a test source, so its primary build signal is successful compilation of all generated test cases.
- It contains many `#[test]` functions and macro expansions, indicating broad unit-test coverage rather than production logic.
- `compile_error!` in `assume_usize_width!` provides an intentional hard failure for unsupported target configurations.
