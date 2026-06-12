# Research: sources/gcc/libgrust/rustc-lib/core/src/char/convert.rs

## Purpose
This file implements conversions into and out of `char`, plus parse and conversion error types. It is where Unicode scalar-value validity checks are enforced for integer-to-`char` conversions.

## Important APIs/Data Structures
- `from_u32` is the safe conversion entry point from `u32` to `Option<char>`.
- `from_u32_unchecked` is the unsafe unchecked constructor.
- `impl From<char> for u32` and `impl From<u8> for char` provide basic widening conversions.
- `impl FromStr for char` parses exactly one Unicode scalar from a string.
- `impl TryFrom<u32> for char` validates the range and surrogate exclusion.
- Error types are `ParseCharError`, internal `CharErrorKind`, and `CharTryFromError`.
- `from_digit` maps a numeric value plus radix to the corresponding ASCII digit letter.

## Control Flow
- `from_u32` delegates to `char::try_from(i).ok()`.
- `from_u32_unchecked` does a debug-mode checked conversion and release-mode `transmute`.
- `FromStr for char` pulls two items from `s.chars()`: zero chars means `EmptyString`, exactly one means success, anything longer means `TooManyChars`.
- `TryFrom<u32>` rejects code points above `char::MAX` and surrogate-range values `0xD800..=0xDFFF`; otherwise it transmutes to `char`.
- `from_digit` first panics on radices above 36, then returns `0-9` or `a-z` encodings when `num < radix`.

## Dependencies
- Uses `TryFrom`, `fmt`, `transmute`, and `FromStr`.
- Depends on `super::MAX` to define the scalar-value upper bound consistently with the enclosing `char` module.

## Integration Points
- `char/methods.rs` forwards `char::from_u32` and `char::from_digit` to this file.
- `char/decode.rs` uses `from_u32_unchecked` once it has already validated decoded code points.
- Parsing through `FromStr` integrates `char` with generic string-parsing APIs across `core` and `std`.

## Risks
- `from_u32_unchecked` is immediately unsound if the caller passes a surrogate or out-of-range value.
- The release-mode unchecked `transmute` assumes the compiler’s `char` representation remains a valid scalar-value bit pattern.
- `from_digit` panics instead of returning `None` for invalid radices, so callers need to distinguish “bad radix” from “digit not representable”.

## Test/Build Signals
- Most APIs are stable and have detailed doctest coverage for success, failure, and panic cases.
- Internal error-description helpers are unstable and doc-hidden, signaling that the public contract is the displayed message and type shape rather than those helper methods.
