# Research: sources/gcc/libgrust/rustc-lib/core/src/char/methods.rs

## Purpose
This file supplies the inherent methods on the primitive `char` type. It covers construction helpers, digit conversion, escaping, UTF-8/UTF-16 sizing and encoding, Unicode property queries, case mapping, and ASCII-specialized utilities.

## Important APIs/Data Structures
- The file defines the `#[lang = "char"]` inherent impl for `char`.
- Major API groups are:
  - constructors and numeric conversion: `decode_utf16`, `from_u32`, `from_digit`, `is_digit`, `to_digit`
  - escaping: `escape_unicode`, `escape_debug`, `escape_default`
  - encoding/size: `len_utf8`, `len_utf16`, `encode_utf8`, `encode_utf16`
  - Unicode properties: `is_alphabetic`, `is_lowercase`, `is_uppercase`, `is_whitespace`, `is_alphanumeric`, `is_control`, `is_numeric`
  - case mapping: `to_lowercase`, `to_uppercase`
  - ASCII helpers: `is_ascii`, `to_ascii_uppercase`, `to_ascii_lowercase`, `eq_ignore_ascii_case`, `make_ascii_uppercase`, `make_ascii_lowercase`, and the `is_ascii_*` predicates
- Internal helpers are `len_utf8(code)`, `encode_utf8_raw`, and `encode_utf16_raw`.

## Control Flow
- Digit parsing splits fast paths for `radix <= 10` versus larger radices; ASCII letter handling is added only when needed.
- Escape construction chooses between simple backslash escapes, direct printable output, and Unicode escapes; `escape_debug_ext` additionally treats grapheme-extending characters specially.
- Unicode property methods fast-path ASCII ranges and defer non-ASCII decisions to generated `unicode::*` tables.
- `to_lowercase` and `to_uppercase` delegate to `unicode::conversions::{to_lower,to_upper}` and wrap the returned `[char; 3]` in iterator adapters.
- `encode_utf8` and `encode_utf16` call the raw helpers, which pattern-match on output buffer size and panic with detailed messages when insufficient capacity is provided.
- `encode_utf8_raw` computes output length via `len_utf8(code)` and writes UTF-8 byte patterns directly.
- `encode_utf16_raw` either writes a BMP unit directly or synthesizes a surrogate pair after subtracting `0x1_0000`.

## Dependencies
- Depends on `slice`, `from_utf8_unchecked_mut`, `unicode::printable::is_printable`, and generated Unicode property/case-conversion tables in `crate::unicode`.
- Pulls iterator and escape/case-mapping types from the enclosing `char` module via `super::*`.

## Integration Points
- `char/mod.rs` hosts the iterator types and re-exports the raw encoding helpers; this file supplies the primitive methods that construct and consume those types.
- The wider standard library relies on these methods for text classification, formatting, parsing, and encoding without needing `std`.
- ASCII byte conversion methods align with the separate `core::ascii` module, but operate at the Unicode-scalar level.

## Risks
- The Unicode classification and case-mapping methods are only as correct as the generated `unicode` tables they call.
- `to_uppercase`/`to_lowercase` are unconditional Unicode mappings, not locale-sensitive mappings; the file explicitly documents Turkish-I style surprises.
- `encode_utf8_raw` and `encode_utf16_raw` accept raw `u32` values, including surrogates, for internal WTF-8/generalized-UTF-8 use; calling code must understand that these are broader than safe `char` encoders.
- Buffer-length panics in encoding functions are part of the contract, so callers must size scratch buffers correctly.

## Test/Build Signals
- Most user-facing methods are stable; some associated constants/functions remain unstable, and the raw encoding helpers are permanently unstable internals for `libstd`.
- The file is dense with doctests, including success cases, panic cases, and locale/case-mapping caveats, which are the strongest embedded behavior checks.
- Several ASCII predicates are `const`-stable, signaling that compile-time evaluation support is an important build-time property of this API surface.
