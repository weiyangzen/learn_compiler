# Research: sources/linux/fs/exfat/nls.c

## Purpose

`nls.c` implements exFAT filename character conversion and case folding. It loads the volume upcase table or a built-in default table, converts between on-disk UTF-16 names and user-visible UTF-8/NLS strings, computes case-insensitive name hashes, validates illegal characters, and frees the upcase table.

## Important APIs/data structures

- Public APIs: `exfat_toupper()`, `exfat_uniname_ncmp()`, `exfat_utf16_to_nls()`, `exfat_nls_to_utf16()`, `exfat_create_upcase_table()`, and `exfat_free_upcase_table()`.
- Important internal helpers: `exfat_convert_char_to_ucs2()`, `exfat_convert_ucs2_to_char()`, `exfat_utf16_to_utf8()`, `exfat_utf8_to_utf16()`, `__exfat_utf16_to_nls()`, `exfat_nls_to_ucs2()`, `exfat_load_upcase_table()`, and `exfat_load_default_upcase_table()`.
- `uni_def_upcase` is the compressed built-in recommended upcase table; `bad_uni_chars` lists disallowed half-width ASCII characters.
- `struct exfat_uni_name` carries UTF-16 name, length, and name hash.

## Control flow

During mount setup, `exfat_create_upcase_table()` scans root-directory dentries for a `TYPE_UPCASE` entry, reads the table sectors, expands compressed table runs into a 65536-entry `vol_utbl`, verifies checksum, and falls back to the built-in default table on non-I/O validation failure. Name creation/lookup calls `exfat_nls_to_utf16()`, which chooses UTF-8 or NLS conversion, validates length and illegal characters, folds through `exfat_toupper()`, and computes the exFAT name hash. Directory iteration and volume-label reads call `exfat_utf16_to_nls()` to convert back to user-visible strings.

## Dependencies

This file depends on kernel UTF-8/UTF-16 helpers, NLS tables, buffer heads, unaligned little-endian reads, directory dentry scanning helpers, checksum helpers, and cluster-to-sector conversion.

## Integration points

`namei.c` uses conversion and comparison for lookup/create/rename and dentry hashing. `dir.c` uses conversion for `readdir` and volume labels. The upcase table is stored in `exfat_sb_info` and used by all case-insensitive comparisons.

## Risks

Lossy conversion is allowed for lookup compatibility but rejected for creation paths by callers. Surrogate pairs cannot round-trip through kernel NLS and are replaced with `_` in non-UTF-8 conversion. The upcase-table loader must avoid leaks on read failure and must verify checksum to prevent wrong case folding. Illegal-character validation intentionally only rejects half-width ASCII invalid characters for Windows compatibility.

## Test/build signals

Tests should cover UTF-8 and non-UTF-8 mounts, invalid bytes, lossy lookup versus creation rejection, surrogate pairs, names over 255 UTF-16 units, illegal ASCII characters, volume upcase checksum mismatch fallback, and case-insensitive lookup collisions. Build signals include UTF conversion helper availability and NLS support selected by Kconfig.
