# Research: sources/linux/fs/nls/nls_cp869.c

## Purpose
This file provides the Linux NLS table for code page 869, a Greek DOS charset. It translates CP869 bytes to Unicode, performs exact Unicode-to-CP869 conversion, and supplies byte-level case maps for filesystem names.

## Important APIs/Data Structures
- `charset2uni[256]` maps bytes to Unicode, including ASCII, Greek letters, symbols, and box-drawing characters.
- Reverse lookup pages `page00`, `page03`, `page20`, and `page25` cover the Unicode pages needed for CP869 exact mappings.
- `page_uni2charset[256]` selects reverse pages using the Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` implement CP869 byte case folding for ASCII and supported Greek/Latin pairs.
- The NLS callbacks are registered in `table` under charset `"cp869"`.

## Control Flow
On load, `init_nls_cp869()` registers the table. `uni2char()` checks output length, locates the reverse page for the Unicode high byte, and writes one CP869 byte if the low-byte slot is nonzero. Missing mappings return `-EINVAL`; no output capacity returns `-ENAMETOOLONG`.

`char2uni()` translates one input byte through `charset2uni`, rejects a zero Unicode result, and returns one consumed byte. Module exit unregisters the table.

## Dependencies
The file depends on the kernel module framework, Linux NLS registration, and errno definitions. It uses generated exact mapping tables derived from Unicode charset data.

## Integration Points
The NLS registry name `cp869` is the integration point for filesystems handling Greek CP869 media. The case maps support lookup behavior in encoded byte space. Module metadata describes it as `NLS Codepage 869 (Greek)`.

## Risks
CP869 and CP737 are both Greek DOS codepages but are not byte-compatible. Choosing the wrong table can pass ASCII tests while corrupting Greek filenames. Reverse conversion only supports exact mapped Unicode values. `char2uni()` ignores `boundlen`, and the zero sentinel rejects Unicode NUL.

## Test/Build Signals
Build checks should compile the reverse page tables and `cp869` module metadata. Runtime tests should include Greek letter round trips, ASCII identity, supported symbol/box-drawing mappings, case map verification, unsupported Unicode returning `-EINVAL`, zero output length returning `-ENAMETOOLONG`, and table registration under `cp869`.
