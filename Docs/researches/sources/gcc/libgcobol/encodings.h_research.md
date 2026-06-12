# Research: sources/gcc/libgcobol/encodings.h

## Purpose
`encodings.h` defines the canonical runtime enum for character encodings recognized by `libgcobol`. It provides a dense symbolic vocabulary for CODE-SET handling, iconv-based conversions, and per-field/per-file encoding metadata.

## Important APIs/data structures
- `enum cbl_encoding_t` is the primary artifact. It contains a very large list of iconv-style names and aliases, from `no_encoding_e` and `custom_encoding_e` through many IBM code pages, ISO encodings, Windows aliases, and `iconv_UTF_8_e`.
- `static inline bool valid_encoding(cbl_encoding_t enc)` accepts any enumerator value up to `iconv_YU_e`.
- Convenience aliases:
  - `ASCII_e`
  - `CP1252_e`
  - `EBCDIC_e`
  - `UTF8_e`
  - `iso646_e`
- `struct encodings_t` packages three properties for lookup tables elsewhere: `supported`, `type`, and a fixed-size `name[32]`.

## Control flow
- The file is declarative. Its effective control flow is external:
  - callers store a `cbl_encoding_t` on fields/files,
  - conversion or charset-mapping code tests it with `valid_encoding`,
  - lookup tables keyed by this enum resolve human-readable names or conversion behavior.
- The enum ordering is also part of the logic because `valid_encoding()` relies on the last enumerator being the upper bound.

## Dependencies
- No heavy header dependencies; this file intentionally isolates the encoding identifier set.
- Consumed by `gcobolio.h` for `cblc_field_t` and `cblc_file_t`.
- Used indirectly by code such as `gfileio.cc`, which asks charset helpers for delimiter mapping and filename conversion based on stored encoding IDs.

## Integration points
- `constants.cc` assigns built-in fields an encoding from this enum, usually `iconv_CP1252_e`.
- `gcobolio.h` embeds `cbl_encoding_t` into ABI-critical runtime structures, so compiler-generated metadata and runtime conversion logic share the same numeric IDs.
- File open/read/write code depends on these IDs to choose charmap stride and delimiter translation.

## Risks
- `valid_encoding()` assumes the enum remains contiguous and that `iconv_YU_e` stays the final valid value; adding sentinels or reordering entries would break that check.
- The enum is large and alias-heavy, so duplicate semantic names mapped to distinct enumerators can complicate normalization logic in downstream tables.
- Because the enum values become serialized into runtime structures and generated artifacts, reordering existing members is an ABI break.
- `struct encodings_t::name[32]` constrains display-name storage and may truncate longer external encoding spellings if not handled carefully by lookup-table authors.

## Test/build signals
- Build signal: successful inclusion across runtime and compiler code confirms the enum and alias macros remain syntactically valid.
- Runtime signal: charset conversion helpers should accept stored enum values and reject out-of-range values via `valid_encoding()`.
- Integration signal: file and field operations should preserve the same numeric encoding values across generated code, constants, and runtime I/O.
- Weak signal: there are no direct executable paths here, so correctness depends on downstream conversion and mapping tests.
