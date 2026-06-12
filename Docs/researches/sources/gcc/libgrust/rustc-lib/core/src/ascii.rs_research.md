# Research: sources/gcc/libgrust/rustc-lib/core/src/ascii.rs

## Purpose
This module implements ASCII-only escaping utilities centered on `escape_default(u8)`. It provides an iterator-based representation of an escaped byte and formatting support to display the escape as text.

## Important APIs/Data Structures
- `EscapeDefault` stores `range: Range<usize>` plus a fixed `[u8; 4]` buffer containing the complete escape sequence.
- `escape_default(c: u8)` maps a byte either to a one-byte printable form, a two-byte simple escape, or a four-byte `\\xNN` escape.
- `EscapeDefault` implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `Display`, and `Debug`.

## Control Flow
- `escape_default` pattern-matches the input byte: tabs/newlines/quotes/backslashes produce two-byte escapes, printable ASCII passes through unchanged, and all other values become hexadecimal escapes.
- `next` and `next_back` advance the internal `Range` and index into the precomputed `data` buffer.
- `Display` converts the still-live portion of the buffer to UTF-8 with `from_utf8_unchecked`; this is sound because the constructor only writes ASCII bytes.

## Dependencies
- Uses `crate::fmt`, `crate::iter::FusedIterator`, `crate::ops::Range`, and `crate::str::from_utf8_unchecked`.
- The implementation is self-contained and does not depend on broader Unicode tables.

## Integration Points
- This module is the byte-level counterpart to `core::char` escaping utilities.
- It is useful anywhere low-level APIs need C-style or Rust-style ASCII-safe escapes for bytes rather than Unicode scalar values.

## Risks
- `Display` relies on the constructor invariant that `data[range]` is always valid UTF-8 ASCII.
- The API intentionally never emits Unicode escapes, so callers expecting source-level escapes for non-ASCII semantics must use a different layer.
- `Debug` is intentionally opaque (`EscapeDefault { .. }`), so debugging actual content requires iteration or display formatting.

## Test/Build Signals
- The module is stable (`core_ascii`) and contains extensive doctest examples covering all escape classes.
- Iterator trait coverage (`DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`) signals that this type is expected to compose cleanly with generic iterator consumers.
