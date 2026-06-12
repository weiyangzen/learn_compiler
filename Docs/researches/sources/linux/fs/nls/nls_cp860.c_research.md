# Research: sources/linux/fs/nls/nls_cp860.c

## Purpose
This file provides the Linux NLS implementation for code page 860, described as a Portuguese DOS charset. It converts CP860 bytes to Unicode, performs exact Unicode-to-CP860 conversion, and provides byte case maps for filesystem filename handling.

## Important APIs/Data Structures
- `charset2uni[256]` maps one CP860 byte to one Unicode code point, including ASCII, Portuguese/Western European accented letters, symbols, and box-drawing characters.
- Reverse lookup pages `page00`, `page03`, `page20`, `page22`, `page23`, and `page25` cover the Unicode ranges represented by CP860.
- `page_uni2charset[256]` routes Unicode high-byte pages to the reverse lookup tables and leaves unsupported pages as `NULL`.
- `charset2lower[256]` and `charset2upper[256]` implement byte-level case folding for this codepage.
- The registered NLS object is `table` with `.charset = "cp860"`.

## Control Flow
`init_nls_cp860()` registers the table on module load. `uni2char()` rejects zero output space, then uses the Unicode high byte to choose a reverse page and the low byte to select the encoded byte. It returns one byte on success, `-EINVAL` for no exact mapping, or `-ENAMETOOLONG` for insufficient output space.

`char2uni()` indexes `charset2uni` with the first raw byte, rejects a zero Unicode value, and otherwise returns one consumed byte. `exit_nls_cp860()` unregisters the NLS table.

## Dependencies
The file depends on kernel module declarations, the Linux NLS API, and errno values. The generated mapping comment states that reverse conversion is exact-only.

## Integration Points
The `cp860` charset registration is consumed by filesystems that need Portuguese DOS filename encoding. The case tables are part of the NLS integration surface for case-insensitive lookup and normalization. Module metadata describes it as `NLS Codepage 860 (Portuguese)`.

## Risks
CP860 overlaps with other Western European DOS codepages but assigns some high bytes differently, so incorrect selection can corrupt only non-ASCII names. Some Unicode punctuation or accented forms do not round-trip because only exact mappings are present. `char2uni()` relies on caller-provided input length. The zero sentinel treats Unicode NUL as invalid.

## Test/Build Signals
Build checks should ensure the static reverse page array and module metadata compile. Runtime tests should validate Portuguese accented letters, ASCII passthrough, box-drawing entries, case conversion tables, failure for unsupported Unicode, `boundlen <= 0` handling in `uni2char()`, and registration as `cp860`.
