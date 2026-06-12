# Research: sources/linux/fs/nls/mac-roman.c

## Purpose

`mac-roman.c` implements the Linux NLS table for the classic Macintosh Roman code page. It is the general Western Macintosh single-byte conversion module used to translate filesystem names between `macroman` bytes and Unicode.

## Important APIs/Data Structures

`charset2uni[256]` maps all possible code-page bytes to Unicode. Reverse conversion uses `page_uni2charset[256]` and page arrays `page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, `pagef8`, and `pagefb`. The `pagefb` coverage includes presentation-form mappings such as ligatures represented in Unicode's Alphabetic Presentation Forms page. `charset2lower[256]` and `charset2upper[256]` provide byte-level case conversion. The static `struct nls_table table` registers `.charset = "macroman"`.

## Control Flow

On load, `init_nls_macroman()` registers the table with the NLS subsystem. On unload, `exit_nls_macroman()` unregisters it. `uni2char()` is the reverse path: it checks `boundlen`, chooses a page by the Unicode high byte, writes the mapped code-page byte if nonzero, and returns `1`; otherwise it returns `-ENAMETOOLONG` or `-EINVAL`. `char2uni()` indexes the forward mapping with the first input byte and returns a single Unicode code point unless the table entry is zero.

## Dependencies

The module depends on Linux module, kernel, string, NLS, and errno headers. Registration and lookup behavior are supplied by `nls_base.c`. The table content is generated from Unicode and charset mapping data, making the correctness of static initializers central to the module.

## Integration Points

Filesystems integrate through `load_nls("macroman")` or equivalent mount configuration, after which the returned `struct nls_table` provides conversion and case folding. This module is also a natural reference pattern for related Macintosh variants because the surrounding control flow is identical and only the generated tables and charset metadata differ.

## Risks

Mac Roman includes characters spread over Latin, Greek-symbol, punctuation, mathematical, box/symbol, private-use, and presentation-form pages, so reverse coverage must be carefully preserved. `0` is both the NUL byte and the unmapped sentinel in reverse tables, limiting normal filename conversion for NUL and requiring callers to treat `-EINVAL` as a data issue. Case-folding mistakes can cause filename aliases or missed matches on filesystems using NLS case tables.

## Test/Build Signals

Successful compilation and module registration are the first signals. Runtime tests should confirm lookup by `macroman`, ASCII identity behavior, round trips for accented Western characters, selected symbols from `page20`/`page21`/`page22`, and ligature or presentation-form mappings from `pagefb`. Boundary tests should verify `-ENAMETOOLONG` when no output space is available and `-EINVAL` for unsupported Unicode.
