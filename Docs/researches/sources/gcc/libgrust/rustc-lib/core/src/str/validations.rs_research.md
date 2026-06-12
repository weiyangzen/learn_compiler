# Research: sources/gcc/libgrust/rustc-lib/core/src/str/validations.rs

## Purpose
This file implements UTF-8 validation and low-level code point decoding helpers for `core::str`. It provides the byte-oriented machinery used to confirm that input byte slices are valid UTF-8, decode code points from forward or reverse byte iterators, classify continuation bytes, and truncate strings without splitting a code point.

## Important APIs and data structures
- UTF-8 decode helpers:
  - `utf8_first_byte(byte, width)` extracts payload bits from a leading byte.
  - `utf8_acc_cont_byte(ch, byte)` appends continuation-byte payload bits.
  - `pub(super) fn utf8_is_cont_byte(byte)` tests whether a byte has `10xxxxxx` shape.
  - `pub fn next_code_point<I>(bytes: &mut I) -> Option<u32>` decodes the next code point from a forward byte iterator.
  - `pub(super) fn next_code_point_reverse<I>(bytes: &mut I) -> Option<u32>` decodes from the back of a double-ended byte iterator.
- Validation core:
  - `pub(super) fn run_utf8_validation(v: &[u8]) -> Result<(), Utf8Error>` is the main validator.
  - `static UTF8_CHAR_WIDTH: [u8; 256]` maps leading-byte values to expected sequence widths.
  - `pub fn utf8_char_width(b: u8) -> usize` exposes that lookup for internal consumers.
- Performance helpers:
  - `NONASCII_MASK` and `contains_nonascii` enable word-sized ASCII fast-path scanning.
  - `unwrap_or_0` simplifies partial-decoding code paths by substituting zero when iterators are exhausted.
- String-boundary helper:
  - `truncate_to_char_boundary(s, max) -> (bool, &str)` backs diagnostic formatting by shortening strings without landing inside a multibyte code point.

## Control flow
- `next_code_point` reads the first byte and immediately returns ASCII bytes `< 128`. For multibyte sequences it accumulates payload bits from one to three continuation bytes, branching on the leading byte range to determine whether this is a 2-, 3-, or 4-byte sequence.
- `next_code_point_reverse` mirrors the operation from the back: it reads the last byte first, detects ASCII immediately, then walks backward through possible continuation bytes and reconstructs the scalar value from right to left.
- `run_utf8_validation` is a single pass over the byte slice:
  - track `index` and remember the start of the current sequence as `old_offset`;
  - if the leading byte is ASCII, try to skip quickly using aligned word-at-a-time scanning over two `usize` blocks per iteration until a non-ASCII byte appears;
  - if non-ASCII, look up expected width in `UTF8_CHAR_WIDTH` and validate the exact byte pattern against RFC 3629 ranges;
  - on failure, return `Utf8Error { valid_up_to, error_len }`, where `error_len` is `None` for unexpected end-of-input and `Some(n)` when the invalid byte occurs within the current sequence.
- The validator uses local macros:
  - `next!()` advances to the next byte or immediately reports an incomplete sequence;
  - `err!()` centralizes construction of `Utf8Error`.
- `truncate_to_char_boundary` is a small backward scan: if `max` is already beyond the string length it returns the original string; otherwise it decrements `max` until `is_char_boundary(max)` holds, then returns the shortened slice.

## Dependencies
- `crate::mem` is used for `size_of::<usize>()` in the ASCII fast path.
- `super::Utf8Error` is the error type returned by validation.
- `truncate_to_char_boundary` depends on the parent `str` implementation's `is_char_boundary` behavior.
- The file intentionally stays local to byte-level utilities and avoids pulling in heavier string infrastructure.

## Integration points
- `converts`-style APIs such as `from_utf8` rely on `run_utf8_validation` to establish the `str` UTF-8 invariant before constructing string slices from bytes.
- `mod.rs` re-exports `next_code_point` under the unstable `str_internals` feature and imports `truncate_to_char_boundary` for safe panic-message truncation in `slice_error_fail`.
- Forward and reverse decoders support iterator implementations elsewhere in `core::str`, especially any component that needs to walk raw bytes while still reconstructing Unicode scalar values.
- `utf8_char_width` and `utf8_is_cont_byte` are internal building blocks for other UTF-8-sensitive code paths in the string subsystem.

## Risks
- UTF-8 validation is correctness-critical. Any bug here could allow invalid byte sequences to be treated as `str`, which would break a core language invariant.
- The ASCII fast path uses aligned raw pointer reads of `usize` blocks. That path depends on correct alignment checks and careful loop bounds.
- `next_code_point` and `next_code_point_reverse` assume a UTF-8-like stream and can decode partial or malformed iterator contents into meaningless values if called outside their intended validated contexts.
- Error reporting must preserve `valid_up_to` and `error_len` semantics exactly; downstream APIs depend on those offsets to produce correct diagnostics or recovery behavior.
- `truncate_to_char_boundary` is simple but used in panic rendering. If it regressed, diagnostic code could slice through multibyte code points while handling another error.

## Test/build signals
- Several items are behind `#[unstable(feature = "str_internals", issue = "none")]`, indicating internal-use surfaces intended for compiler/runtime plumbing rather than general stable consumption.
- The validator comments cite RFC 3629 and spell out accepted byte ranges, which serves as an explicit specification reference inside the implementation.
- The prevalence of `#[inline]` and `#[inline(always)]` on hot helpers signals that performance matters in addition to correctness, especially for UTF-8 validation on ASCII-heavy input.
- There are no local unit tests in this file. Confidence signals come from tight documentation comments, explicit RFC-derived matching logic, and the fact that core string conversion paths depend on this validator.
