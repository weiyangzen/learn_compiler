# Research: sources/gcc/libgrust/rustc-lib/core/tests/str_lossy.rs

## Purpose
Tests lossy UTF-8 decoding via `core::str::lossy::Utf8Lossy`, including chunk iteration over valid and broken byte sequences plus `Display` and `Debug` formatting behavior.

## Important APIs/data structures
- `Utf8Lossy::from_bytes`
- `Utf8Lossy::chunks()`
- `Utf8LossyChunk { valid, broken }`
- Formatting through `to_string()` and `format!("{:?}", ...)`

## Control flow
The main `chunks` test walks through many byte patterns: valid UTF-8, isolated invalid bytes, truncated multibyte prefixes, invalid lead bytes, overlong forms, surrogate ranges, and valid supplementary-plane characters. Each iterator step is compared against an expected `Utf8LossyChunk`. Separate tests then verify that `Display` inserts replacement characters while `Debug` escapes invalid bytes and preserves valid decoded text.

## Dependencies
- Depends on `core::str::lossy::*`.
- Uses allocation-backed formatting in the test environment.

## Integration points
- Encodes the contract for incremental lossy UTF-8 decoding used by string conversion/display paths.
- Validates both chunk-structured output and end-user-facing formatted representations.

## Risks
- Unicode edge cases are subtle; this file covers many malformed sequences but still samples rather than exhaustively enumerating them.
- Formatting expectations are exact, so changes in escaping policy or replacement handling will fail tests.

## Test/build signals
- Clear, example-driven unit tests with strong expected outputs.
- Good signal for regressions in invalid UTF-8 handling.
