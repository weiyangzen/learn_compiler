# Research: sources/gcc/libgrust/rustc-lib/core/src/str/converts.rs

## Purpose

This file implements conversion between byte slices and string slices. It provides the validated safe entry points and the unchecked unsafe casts that underpin `str::from_utf8`-style APIs.

## Important APIs and Data Structures

- Safe conversions:
  - `pub fn from_utf8(v: &[u8]) -> Result<&str, Utf8Error>`
  - `pub fn from_utf8_mut(v: &mut [u8]) -> Result<&mut str, Utf8Error>`
- Unsafe conversions:
  - `pub const unsafe fn from_utf8_unchecked(v: &[u8]) -> &str`
  - `pub unsafe fn from_utf8_unchecked_mut(v: &mut [u8]) -> &mut str`
- Key data dependency:
  - `Utf8Error` from `super::error`
- The file does not define new structs; it focuses on converting the representation of `[u8]` to `str`.

## Control Flow

- `from_utf8`:
  - runs `run_utf8_validation(v)?`
  - returns `Ok(unsafe { from_utf8_unchecked(v) })` after successful validation
- `from_utf8_mut` follows the same pattern but returns `&mut str`
- `from_utf8_unchecked`:
  - uses `mem::transmute` from `&[u8]` to `&str`
  - relies on caller-supplied UTF-8 validity and the layout equivalence of `&str` and `&[u8]`
- `from_utf8_unchecked_mut`:
  - casts `&mut [u8]` through `*mut [u8]` to `*mut str`
  - dereferences the raw pointer back to a mutable string slice

## Dependencies

- `super::validations::run_utf8_validation` for safe validation
- `super::Utf8Error` for reporting decode failures
- `crate::mem` for `transmute`

## Integration Points

- This is the conversion layer used by the rest of the `str` subsystem:
  - `str::iter` uses `from_utf8_unchecked` when an iterator already preserves UTF-8 invariants
  - `str::lossy` also uses `from_utf8_unchecked` after validating chunk boundaries manually
- The functions correspond to public `core::str` / `std::str` APIs, so they are widely used at library boundaries where bytes first become strings.
- The mutable forms matter for APIs that manipulate byte buffers in place and then reinterpret them as strings once validated.

## Risks

- The unchecked variants are immediate undefined behavior if the input is not valid UTF-8. There is no internal fallback or partial validation.
- `from_utf8_unchecked` depends on representation assumptions between `&[u8]` and `&str`; that is stable library/compiler contract territory, not something ordinary code could safely assume on its own.
- `from_utf8_mut` returns `&mut str`, so callers must preserve UTF-8 validity for the entire mutable lifetime after conversion.
- The safe APIs validate the entire slice each time. Callers who need incremental decoding or partial progress must use lower-level validation/error APIs elsewhere.

## Test/Build Signals

- The file includes multiple doc examples for successful and failing conversions, including mutable conversion.
- `from_utf8_unchecked` is marked `const` under an unstable feature gate, indicating active work around compile-time string construction while preserving the same safety contract.
- The safe APIs are stable long-standing surface (`rust1` and `str_mut_extras`), so compatibility expectations are high and validation behavior is part of core language/library semantics.
