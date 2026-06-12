# Research: sources/linux/fs/nls/nls_cp863.c

## Purpose
This file implements the Linux NLS table for code page 863, described as Canadian French. It translates CP863 bytes to Unicode, supports exact Unicode-to-CP863 conversion, and provides byte case maps for filesystem filename lookup and normalization.

## Important APIs/Data Structures
- `charset2uni[256]` is the forward mapping table for ASCII, French/Latin accented characters, symbols, math entries, and box-drawing characters.
- Reverse lookup pages `page00`, `page01`, `page03`, `page20`, `page22`, `page23`, and `page25` are used by Unicode-to-byte conversion.
- `page_uni2charset[256]` selects reverse pages based on the high byte of the Unicode code point.
- `charset2lower[256]` and `charset2upper[256]` implement CP863-specific byte case folding.
- `table` exposes charset `"cp863"` with the conversion callbacks and case maps.

## Control Flow
`init_nls_cp863()` registers the table at module load. `uni2char()` checks `boundlen`, decomposes the Unicode value into high and low bytes, selects a reverse page, and emits a single CP863 byte only for nonzero exact entries. Missing mappings return `-EINVAL`.

`char2uni()` maps one raw input byte through `charset2uni`, rejects `0x0000`, and returns one consumed byte. `exit_nls_cp863()` unregisters the table on unload.

## Dependencies
The file uses the Linux module and NLS APIs plus errno definitions. Its generated tables are based on Unicode charset data and preserve only exact reverse mappings.

## Integration Points
Filesystem code integrates with this file through the NLS registry name `cp863`. Legacy media with Canadian French DOS filenames can use it for import/export conversion and case-insensitive comparisons. The module metadata says `NLS Codepage 863 (Canadian French)`.

## Risks
CP863 differs from CP850 and other Latin DOS pages in high-byte assignments, so a wrong charset choice can silently alter accented filenames. Unicode-to-byte conversion rejects unrepresented French characters or composed variants. The zero sentinel makes Unicode NUL invalid. Case folding is limited to the table and should not be treated as complete Unicode locale casing.

## Test/Build Signals
Build checks should compile the page tables and module lifecycle declarations. Runtime tests should include Canadian French accented bytes, ASCII identity, box-drawing round trips, upper/lower byte pairs, unsupported Unicode returning `-EINVAL`, zero output space returning `-ENAMETOOLONG`, and successful `cp863` registration.
