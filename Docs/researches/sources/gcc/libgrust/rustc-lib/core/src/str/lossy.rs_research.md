# Research: sources/gcc/libgrust/rustc-lib/core/src/str/lossy.rs

## Purpose

This file implements lossy UTF-8 viewing and formatting. It provides a borrowed wrapper over bytes that can be iterated or formatted as text while replacing invalid byte sequences with `U+FFFD`.

## Important APIs and Data Structures

- `pub struct Utf8Lossy { bytes: [u8] }`
  - unsized wrapper over a byte slice
- Constructors and traversal:
  - `Utf8Lossy::from_str`
  - `Utf8Lossy::from_bytes`
  - `Utf8Lossy::chunks`
- Iterator and chunk type:
  - `pub struct Utf8LossyChunksIter<'a> { source: &'a [u8] }`
  - `pub struct Utf8LossyChunk<'a> { valid: &'a str, broken: &'a [u8] }`
- Formatting impls:
  - `impl fmt::Display for Utf8Lossy`
  - `impl fmt::Debug for Utf8Lossy`

## Control Flow

- `from_str` delegates to `from_bytes(s.as_bytes())`.
- `from_bytes` uses `mem::transmute` to reinterpret `&[u8]` as `&Utf8Lossy`, relying on identical layout and not requiring the bytes to be valid UTF-8.
- `chunks()` initializes an iterator over the remaining byte source.
- `Utf8LossyChunksIter::next` performs a manual forward scan:
  - returns `None` if the source is empty
  - advances byte by byte
  - accepts ASCII immediately
  - for non-ASCII lead bytes, determines expected width with `utf8_char_width`
  - validates continuation bytes and special boundary rules for 2-, 3-, and 4-byte sequences
  - on the first failure, returns a `Utf8LossyChunk` containing:
    - `valid`: the verified prefix converted with `from_utf8_unchecked`
    - `broken`: the offending byte subsequence
    - and advances `self.source` past the broken region
  - if the whole remaining source is valid, returns one final chunk with `broken: &[]`
- `Display`:
  - special-cases the empty string
  - iterates chunks, writes valid text directly, and inserts `REPLACEMENT_CHARACTER` when `broken` is non-empty
  - if the entire byte slice is valid in one chunk, it returns the direct `str` formatting path
- `Debug`:
  - wraps output in quotes
  - escapes valid Unicode text with `escape_debug`
  - formats broken bytes as `\\xNN`

## Dependencies

- `super::from_utf8_unchecked` for zero-copy conversion of validated prefixes
- `super::validations::utf8_char_width` for lead-byte width classification
- `crate::char` for `REPLACEMENT_CHARACTER`
- `crate::fmt::{self, Write}` for display/debug output
- `crate::mem` for the unsized wrapper transmute

## Integration Points

- This file is the internal basis for “lossy” UTF-8 rendering behavior, analogous to `String::from_utf8_lossy` style output but implemented here as a borrowed view plus iterator.
- The chunk iterator exposes a finer-grained integration point than final formatting:
  - callers can inspect valid spans and invalid byte runs separately
  - formatting code then chooses whether to print replacement characters or explicit hex escapes
- It complements `str/converts.rs` and `str/error.rs`:
  - `converts.rs` rejects invalid UTF-8
  - `lossy.rs` preserves progress and produces displayable output instead

## Risks

- The file manually reimplements enough UTF-8 validation to find chunk boundaries. Any divergence from the canonical validator could create incorrect chunking or admit invalid sequences.
- `from_bytes` is an unsized-layout transmute. That is internal-library-level code and safe only because `Utf8Lossy` is intentionally a transparent byte wrapper in practice.
- The iterator treats one invalid sequence at a time and advances source accordingly; mistakes in how many bytes are consumed after an error would cause skipped or repeated bytes.
- `Display` and `Debug` have different broken-byte policies (`U+FFFD` vs `\\xNN`), so downstream code must choose the interface that matches its diagnostics needs.

## Test/Build Signals

- The `Utf8LossyChunk` struct derives `PartialEq`, `Eq`, and `Debug`, which strongly suggests intended unit testing at the chunk level, not only through formatted strings.
- `Utf8Lossy` and its iterator are marked unstable under `str_internals`, signaling internal use and lower API stability than the public `str` conversion surface.
- The formatting implementations encode explicit semantics for valid-only, mixed, and empty inputs, which are natural targets for focused output tests even though no dedicated tests appear in this file.
