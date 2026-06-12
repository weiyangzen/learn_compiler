# Research: sources/gcc/libgcobol/charmaps.h

## Purpose

`charmaps.h` defines the public encoding and character-map interface used by `libgcobol`. It describes the COBOL runtime’s four encoding domains, publishes global character-state variables and conversion tables, and implements the `charmap_t` class inline so callers can reason about encoded character width, sign semantics, figurative constants, and buffer operations.

## Important APIs/Data Structures

- Global declarations expose runtime character policy: decimal/quote/high-value globals, currency sign state, `__gg__display_encoding`, `__gg__national_encoding`, and `__gg__console_encoding`.
- Encoding-related constants include `DEFAULT_SOURCE_ENCODING`, `DEFAULT_32_ENCODING`, `REPLACEMENT_CHARACTER`, `DEFAULT_HIGH_VALUE_*`, and the ASCII symbolic byte macros such as `ascii_space`, `ascii_0`, `ascii_query`, and `ascii_newline`.
- Conversion API declarations:
  `__gg__encoding_iconv_name`, `__gg__encoding_iconv_type`, `__gg__iconverter`, `__gg__miconverter`, and `__gg__get_charmap`.
- `charmap_t` is the central data structure. Its state includes:
  `m_encoding`, validity and endianness flags, BOM tracking, UTF-8 likeness, byte stride, numeric sign type, and `m_map_of_encodings` for memoized ASCII-to-target character conversion.
- The header also declares the fixed translation tables used by `charmaps.cc`.

## Control Flow

- `charmap_t` construction probes an encoding by converting `"0"` from the default source encoding into the target encoding, then infers stride, endianness, BOM presence, and whether the encoding behaves like ASCII or EBCDIC for numeric sign handling.
- A second probe converts the CP1252 Euro sign to decide whether the encoding behaves like UTF-8.
- `mapped_character()` lazily converts a single default-source byte into the target encoding and caches the result.
- Higher-level helpers (`decimal_point`, `quote_character`, `high_value_character`, `figconst_character`) derive runtime-special characters from the cached mapping rules.
- Buffer operations (`memset`, `putch`, `getch`, `strlen`, `strtoull`) interpret byte sequences according to `m_stride`, allowing callers to manipulate encoded COBOL data without hard-coding byte widths.

## Dependencies

- Uses POSIX and iconv headers directly: `unistd.h`, `limits.h`, and `iconv.h`.
- Depends on `cbl_encoding_t` from `encodings.h` and numeric sign constants from `common-defs.h`.
- Calls back into `__gg__iconverter` and `__gg__encoding_iconv_name`, so the header’s inline methods depend on the implementation in `charmaps.cc`.

## Integration Points

- This header is the shared contract between encoding-aware runtime code and the conversion backend in `charmaps.cc`.
- Numeric display sign helpers (`is_digit_negative`, `set_digit_negative`) integrate directly with COBOL zoned-decimal handling defined in `common-defs.h`.
- The figurative-constant helpers align encoding behavior with broader COBOL runtime semantics such as `LOW-VALUE`, `SPACE`, `QUOTE`, and `HIGH-VALUE`.
- Any runtime subsystem that reads or writes encoded byte buffers can use the inline `putch`, `getch`, `strlen`, and `memset` utilities.

## Risks

- Much of the implementation is inline in the header, so subtle logic changes can create broad rebuild and ABI-surface impact.
- The constructor infers encoding properties heuristically from iconv behavior; uncommon encodings that do not resemble the expected ASCII/EBCDIC/UTF forms may be marked invalid or mishandled.
- `memset`, `putch`, and `getch` assume callers pass buffer sizes and locations aligned to `m_stride`; misuse will corrupt encoded data.
- Comments in `getch` acknowledge incomplete handling for UTF-8 and UTF-16 multi-unit characters, so full Unicode semantics are intentionally partial.

## Test/Build Signals

- Successful compilation of translation units including this header requires `encodings.h`, `common-defs.h`, and iconv visibility.
- Functional validation should focus on constructor inference for representative encodings, digit sign manipulation for ASCII vs EBCDIC, and correct figurative constant materialization across 1-, 2-, and 4-byte encodings.
- No dedicated tests are defined here; confidence depends on downstream runtime tests that exercise encoded field operations.
