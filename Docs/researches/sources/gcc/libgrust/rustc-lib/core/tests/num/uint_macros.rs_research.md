# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/uint_macros.rs

## Purpose
Defines the reusable macro that generates the full unsigned-integer conformance test suite for `u8`, `u16`, `u32`, and `u64`.

## Important APIs/data structures
- `uint_module!($T, $T_i)`: top-level macro generating a `tests` module.
- Constants inside generated modules: `A`, `B`, `C`, `_0`, `_1`.
- Tested APIs include bitwise traits (`BitAnd`, `BitOr`, `BitXor`, `Not`, `Shl`, `Shr`), counting methods, rotations, byte swapping, bit reversal, endian conversions, checked division, parsing, radix parsing, and power families (`pow`, `wrapping_pow`, `checked_pow`, `overflowing_pow`, `saturating_pow`).
- Helper `from_str<T>` wraps `FromStr::from_str(...).ok()`.

## Control flow
When invoked, the macro emits a `#[cfg(test)] mod tests` containing a fixed sequence of `#[test]` functions. Those tests exercise arithmetic invariants, bitwise behavior, count/leading/trailing queries, rotate and byte-order roundtrips, parser success and failure cases, and overflow semantics for the power methods. The suite uses constants and repeated assertions rather than dynamic branching, except for simple helper logic in parsing and power overflow reasoning.

## Dependencies
- Depends on `core::$T_i::*` for constants like `MAX`, `MIN`, and associated methods on the unsigned type.
- Depends on `crate::num::test_num` from the parent module.
- Uses `std::str::FromStr` in the test environment.

## Integration points
- Consumed by `u8.rs`, `u16.rs`, `u32.rs`, and `u64.rs`.
- Centralizes unsigned-number regression coverage so all supported widths share the same expectations.

## Risks
- A bug in the macro affects every unsigned type simultaneously.
- Some constants and rotation tests use word-size assumptions such as rotating by `64`; those remain valid for the covered widths but would need reconsideration for other widths.
- The macro intentionally mixes generic `$T` tests with a few hard-coded `u16`/`u32` parse examples, which is acceptable but slightly asymmetric.

## Test/build signals
- The macro emits dense unit coverage for unsigned integer APIs.
- Successful compilation across all invocations shows the unsigned API surface remains uniform enough for one shared harness.
