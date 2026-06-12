# Research: sources/gcc/libgrust/rustc-lib/core/src/convert/num.rs

## Purpose
This file provides the primitive numeric conversion implementation layer for `core::convert`. It defines the unstable `FloatToInt` trait for unchecked float-to-int conversion and generates a large matrix of `From` and `TryFrom` impls for primitive and non-zero integer types.

## Important APIs/data structures
- `mod private` with sealed trait `Sealed` prevents external `FloatToInt` impls.
- `pub trait FloatToInt<Int>: private::Sealed + Sized` with `unsafe fn to_int_unchecked(self) -> Int`.
- Macros:
  - `impl_float_to_int!` for `f32`/`f64` unchecked integer conversion impls.
  - `impl_from!`, `impl_from_bool!` for lossless primitive `From` impls.
  - `try_from_unbounded!`, `try_from_lower_bounded!`, `try_from_upper_bounded!`, `try_from_both_bounded!` for bounded `TryFrom` impls.
  - `rev!` to invert macro argument order.
  - `nzint_impl_from!`, `nzint_impl_try_from_int!`, `nzint_impl_try_from_nzint!` for non-zero integer conversions.
- Error type dependency: `crate::num::TryFromIntError`.
- Non-zero types imported from `crate::num::{NonZero*}` for conversion coverage.

## Control flow
Most logic is macro-generated:
- Lossless `From` impls perform simple `as` casts.
- Bounded `TryFrom` impls compare inputs against `MIN`/`MAX` or zero and return `Err(TryFromIntError(()))` on overflow/underflow.
- `FloatToInt::to_int_unchecked` dispatches to `crate::intrinsics::float_to_int_unchecked`.
- Pointer-sized conversions are split into `#[cfg(target_pointer_width = "...")]` modules, so the active impl set depends on build target width.
- Non-zero conversion paths either call `Self::new(value)` or unwrap the inner non-zero value and re-wrap it with `new_unchecked` after checked conversion.

## Dependencies
- `use super::{From, TryFrom}` ties the file to `convert/mod.rs` trait definitions.
- `crate::intrinsics::float_to_int_unchecked` powers unsafe float conversion.
- `crate::num::TryFromIntError` and many `NonZero*` types provide the data model for failures and non-zero wrappers.
- Conditional compilation on `target_pointer_width` controls portability-sensitive impls.

## Integration points
- Exported indirectly through `core::convert` via `pub use num::FloatToInt`.
- Supplies the primitive conversion ecosystem that generic code expects from `From`/`TryFrom`.
- The non-zero impl matrix integrates with APIs that model sentinel-free integer states.
- Pointer-width-specific impl modules ensure `usize`/`isize` behavior stays target-aware.

## Risks
- `to_int_unchecked` is unsafe and relies entirely on the caller to avoid out-of-range, NaN, or otherwise invalid conversions.
- The conversion matrix is macro-heavy; mistakes in bounds logic would replicate broadly.
- Portability constraints around `usize`/`isize` are subtle, especially for future architectures wider than current common targets.
- Non-zero conversions use `new_unchecked` after checked inner conversion; the safety argument depends on preserving the non-zero invariant exactly.

## Test/build signals
- Dense `#[stable]`/`#[unstable]` annotations show which conversion families are public guarantees versus experimental.
- Numerous architecture `cfg` blocks are a strong signal that cross-target build coverage matters.
- The file’s design is table-driven by macros rather than ad hoc impls, which reduces repetition but makes regression testing of generated combinations important.
