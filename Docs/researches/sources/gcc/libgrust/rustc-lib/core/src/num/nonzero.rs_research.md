# Research: sources/gcc/libgrust/rustc-lib/core/src/num/nonzero.rs

## Purpose
This file defines the `NonZero*` integer wrappers used for niche optimization and nonzero-value invariants. It generates the signed and unsigned nonzero types, formatting impls, bitwise-or behavior, and parsing from strings.

## Important APIs/Data Structures
- Macros:
  - `impl_nonzero_fmt!` generates forwarding `fmt` trait impls.
  - `nonzero_integers!` defines the wrapper structs and core methods.
  - `from_str_radix_nzint_impl!` provides `FromStr`.
- Types generated:
  - Unsigned: `NonZeroU8`, `NonZeroU16`, `NonZeroU32`, `NonZeroU64`, `NonZeroU128`, `NonZeroUsize`
  - Signed: `NonZeroI8`, `NonZeroI16`, `NonZeroI32`, `NonZeroI64`, `NonZeroI128`, `NonZeroIsize`
- Per-type APIs:
  - `unsafe const fn new_unchecked`
  - `const fn new -> Option<Self>`
  - `const fn get -> primitive`
  - `From<NonZeroT> for T`
  - `BitOr`/`BitOrAssign` combinations with self and primitive
  - Formatting traits `Debug`, `Display`, `Binary`, `Octal`, `LowerHex`, `UpperHex`

## Control Flow
- Construction is simple:
  - `new` branches on `n != 0`.
  - `new_unchecked` trusts the caller and directly wraps the value.
- `BitOr` implementations preserve the nonzero invariant by reasoning that OR with any nonzero operand stays nonzero, then using `new_unchecked`.
- `FromStr` parses through shared decimal `from_str_radix(src, 10)` and maps zero results into `ParseIntError { kind: IntErrorKind::Zero }`.

## Dependencies
- Uses `crate::fmt`, `crate::ops::{BitOr, BitOrAssign}`, `crate::str::FromStr`.
- Imports shared parsing from `super::from_str_radix`.
- Uses `ParseIntError` and `IntErrorKind` from the sibling `num` module.

## Integration Points
- Re-exported publicly from [`num/mod.rs`](../../../../../../../../../../sources/gcc/libgrust/rustc-lib/core/src/num/mod.rs).
- The `#[rustc_layout_scalar_valid_range_start(1)]` and `#[rustc_nonnull_optimization_guaranteed]` attributes are consumed by the compiler to enable layout optimizations such as `Option<NonZeroT>` having the same size as `T`.
- Formatting and parsing behavior align these wrappers with primitive integer ergonomics.

## Risks
- `new_unchecked` is unsafe and unsound if zero slips through.
- The niche-layout guarantees are compiler-facing ABI contracts; changing representation or attributes would have far-reaching consequences.
- `BitOr` correctness relies on preserving the invariant through all overload combinations.
- Parsing currently hardcodes base 10 via `FromStr`; callers needing other radices must not assume broader support.

## Test/Build Signals
- Stability annotations differ between unsigned and signed nonzero families, reflecting staged language support.
- The size-optimization documentation implies tests around `size_of::<Option<NonZeroT>>()`.
- `FromStr` behavior is indirectly validated through shared integer parser tests plus dedicated nonzero parse cases.
