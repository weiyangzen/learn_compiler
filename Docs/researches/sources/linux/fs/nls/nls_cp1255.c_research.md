# Research: sources/linux/fs/nls/nls_cp1255.c

## Purpose

`nls_cp1255.c` implements the Linux NLS table for Windows Hebrew code page 1255 and also advertises an ISO-8859-8 alias. It converts filesystem names between CP1255/ISO-8859-8-style bytes and Unicode Hebrew text.

## Important APIs/Data Structures

The forward mapping table is `charset2uni[256]`. Reverse mappings are held in `page00`, `page01`, `page02`, `page05`, `page20`, and `page21`, selected through `page_uni2charset[256]`; `page05` is the Hebrew Unicode block. `charset2lower[256]` and `charset2upper[256]` provide case tables, though Hebrew letters themselves are not cased like Latin scripts. The static `struct nls_table table` uses `.charset = "cp1255"` and `.alias = "iso8859-8"`, and the module declares `MODULE_ALIAS_NLS(iso8859-8)`.

## Control Flow

`init_nls_cp1255()` registers the table with the NLS core, and `exit_nls_cp1255()` unregisters it. `uni2char()` validates output capacity, selects a reverse page from the Unicode high byte, emits the mapped byte if present, and returns an errno otherwise. `char2uni()` maps a single byte to Unicode through `charset2uni` and rejects `0x0000`.

## Dependencies

The module includes Linux module, kernel, string, NLS, and errno headers. It depends on shared NLS registration, alias lookup, and module autoload behavior from `nls_base.c`. Its generated data covers Hebrew letters and marks plus Latin and punctuation ranges used by CP1255.

## Integration Points

Filesystems can load this table by requesting either `cp1255` or the alias `iso8859-8`. The alias field participates in `find_nls()` comparisons, while `MODULE_ALIAS_NLS(iso8859-8)` supports module alias discovery. The table supplies conversion and case arrays to filesystem name handling.

## Risks

Alias behavior is an integration risk: requests for `iso8859-8` resolve to this CP1255 table, so any semantic difference between the encodings must be acceptable to callers. Hebrew combining marks and punctuation require exact generated mappings. Since Hebrew has no ordinary upper/lower distinction, Latin case folding should still work while Hebrew bytes should not be accidentally transformed.

## Test/Build Signals

Build signals include successful compilation, registration, and module alias generation for `iso8859-8`. Runtime tests should verify lookup by both `cp1255` and `iso8859-8`, representative Hebrew letters and marks from Unicode page `0x05`, ASCII and Latin punctuation behavior, invalid Unicode failures, and stable case-table behavior for both Latin and Hebrew byte ranges.
