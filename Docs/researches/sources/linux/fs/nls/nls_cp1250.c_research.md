# Research: sources/linux/fs/nls/nls_cp1250.c

## Purpose

`nls_cp1250.c` implements the Linux NLS table for Windows code page 1250, used for Slavic and Central European languages. It converts filesystem names between CP1250 bytes and Unicode and registers the table as an NLS module.

## Important APIs/Data Structures

The forward table is `charset2uni[256]`. Reverse mappings are split into `page00`, `page01`, `page02`, `page20`, and `page21`, selected through `page_uni2charset[256]`. `charset2lower[256]` and `charset2upper[256]` provide CP1250-aware case folding for Central European letters. The static `struct nls_table table` exposes `.charset = "cp1250"` with `uni2char()` and `char2uni()`.

## Control Flow

`init_nls_cp1250()` registers the table during module initialization, and `exit_nls_cp1250()` unregisters it on exit. `uni2char()` validates output capacity, indexes the reverse mapping page for the Unicode high byte, emits one CP1250 byte for a nonzero mapping, and otherwise returns `-EINVAL`. `char2uni()` reads the current byte from `charset2uni`, rejects zero, and returns one consumed byte.

## Dependencies

The module includes Linux module, kernel, string, NLS, and errno headers. It depends on the NLS base registry functions and on generated Unicode/charset mapping data. The module description identifies the table as `NLS Windows CP1250 (Slavic/Central European Languages)`.

## Integration Points

Filesystems that request `cp1250` through mount options or conversion settings receive this table from the NLS core. Its case arrays affect case-insensitive filename comparison for Central European names. Module lifecycle macros connect the table to normal kernel module load and unload behavior.

## Risks

Central European diacritics require precise forward, reverse, and case mappings; inconsistent generated data can produce incorrect round trips or case aliases. Reverse mappings are sparse and cannot represent arbitrary Unicode. The use of zero as the unmapped sentinel means NUL is not a normal convertible filename character and should remain rejected.

## Test/Build Signals

Build success should confirm the table and lifecycle symbols compile cleanly. Runtime tests should verify registration under `cp1250`, ASCII identity behavior, representative Polish/Czech/Slovak/Hungarian/Slovenian/Croatian characters, punctuation from Unicode pages `0x20` and `0x21`, `-ENAMETOOLONG` for empty output buffers, and `-EINVAL` for unmapped Unicode.
