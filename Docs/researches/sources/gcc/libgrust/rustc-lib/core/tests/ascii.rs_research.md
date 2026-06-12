# Research: sources/gcc/libgrust/rustc-lib/core/tests/ascii.rs

## Purpose
This file validates ASCII-specific classification and case-conversion APIs for bytes, chars, strings, byte slices, vectors, and mutable string slices. It also stress-tests the optimized `is_ascii` implementation against alignment and size edge cases.

## Important APIs/data structures
- `is_ascii`, `is_ascii_*` family, `to_ascii_uppercase`, `to_ascii_lowercase`, `make_ascii_uppercase`, `make_ascii_lowercase`, `eq_ignore_ascii_case`.
- `core::char::from_u32` for generating test characters.
- Macros `assert_all!` and `assert_none!` for exhaustive category checking.
- Helper `is_ascii_baseline` and `repeat_concat` inside the alignment stress test.

## Control flow
- Early tests compare ASCII transformations against expected behavior while confirming non-ASCII code points remain unchanged.
- Macro-driven tests exhaustively check ASCII character classes across alphabetic, digit, hex, punctuation, graphic, whitespace, and control categories.
- `test_is_ascii_align_size_thoroughly` compares `slice.is_ascii()` to a simple byte-by-byte baseline across varying lengths and misaligned heads/tails/mids.
- `ascii_const` confirms `char::is_ascii` and `u8::is_ascii` are const-usable.

## Dependencies
- Depends on `core::char`, iterator helpers, and standard string/vec mutation operations.
- Uses `cfg!(miri)` and `#[cfg(miri)]` to trim the exhaustive search space under Miri.

## Integration points
- Covers the ASCII fast path that higher-level text handling relies on for cheap classification and case folding.
- The alignment stress test directly targets internal optimized implementations that may use word-at-a-time scans and pointer arithmetic.
- Interacts conceptually with Unicode tests by ensuring ASCII-only APIs do not accidentally become Unicode-aware.

## Risks
- The main risk area is the optimized `is_ascii` implementation; alignment-sensitive bugs could pass casual tests but fail here.
- The tests intentionally assert that non-ASCII characters such as `Ü`, `İ`, `K`, and `ß` are left unchanged by ASCII-only operations, so mixing Unicode logic into these paths would regress behavior.
- Class-category macros cover only ASCII bytes encoded in UTF-8-compatible strings; they do not validate malformed byte sequences outside the safe string cases.

## Test/build signals
- Strong signal that ASCII APIs must preserve non-ASCII inputs verbatim.
- Thorough misalignment coverage indicates past or expected risk around pointer-manipulating implementations.
- Includes const-usage checks for compile-time availability.
