# Research: sources/gcc/libgrust/rustc-lib/core/src/char/mod.rs

## Purpose
This module is the top-level home for `char` support code in `libcore`. It ties together the `convert`, `decode`, and `methods` submodules, re-exports stable APIs, defines core `char` constants, and implements the iterator types used by escape and case-conversion methods.

## Important APIs/Data Structures
- Stable re-exports include `from_u32`, `from_digit`, `from_u32_unchecked`, `ParseCharError`, `CharTryFromError`, `decode_utf16`, `DecodeUtf16`, `DecodeUtf16Error`, and `UNICODE_VERSION`.
- Internal constants define UTF-8 tags and range cutoffs used by raw encoders.
- Public constants are `MAX` and `REPLACEMENT_CHARACTER`.
- Iterator/data types are `EscapeUnicode`, `EscapeDefault`, `EscapeDebug`, `ToLowercase`, `ToUppercase`, and the internal `CaseMappingIter`.
- `EscapeUnicodeState`, `EscapeDefaultState`, and `CaseMappingIter` encode iterator progress explicitly.

## Control Flow
- `EscapeUnicode` walks through a small state machine: backslash, `u`, left brace, one or more hex digits, right brace, then done.
- `EscapeDefault` either emits a one-character literal, a two-character backslash escape, or delegates iteration to an embedded `EscapeUnicode`.
- `EscapeDebug` is a thin wrapper around `EscapeDefault`.
- `CaseMappingIter` stores up to three mapped characters and shifts from `Three` to `Two` to `One` to `Zero` as iteration proceeds.
- `Display` impls uniformly render by iterating through the remaining characters rather than reconstructing strings separately.

## Dependencies
- Depends on the sibling modules `convert`, `decode`, and `methods`.
- Uses `crate::fmt::{self, Write}` and `crate::iter::FusedIterator`.
- Re-exports `crate::unicode::UNICODE_VERSION`, making Unicode table versioning visible at the `char` module boundary.

## Integration Points
- `char/methods.rs` constructs the escape and case-mapping iterator types defined here.
- `char/convert.rs` and `char/decode.rs` are surfaced to users almost entirely through this module.
- The raw encoding helpers are re-exported as perma-unstable hooks for `libstd`, showing this file sits between user-facing `char` APIs and lower-level string/OS abstractions.

## Risks
- Iterator correctness depends on compact state encodings remaining synchronized with `len`, `last`, and `Display`; small mistakes here would produce malformed escapes or incorrect size hints.
- `CaseMappingIter::new` uses `'\0'` as a sentinel for “no additional mapped character”, so it assumes conversion tables never need to distinguish an actual trailing NUL mapping from absence.
- The module mixes stable API exports with permanently unstable internals, so accidental exposure changes would have ecosystem consequences.

## Test/Build Signals
- Core exports and iterator types are broadly stable, with a few internals intentionally marked unstable for `libstd` only.
- Exact-size and fused iterator impls on escape and case-mapping types indicate these iterators are expected to satisfy strong generic iterator contracts.
- The file itself has little executable logic beyond iterator state machines, so its main validation signals are trait coverage and the extensive doctests attached to the methods that instantiate these types.
