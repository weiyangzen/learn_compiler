# Research: sources/linux/fs/nls/mac-croatian.c

## Purpose
This file implements the `maccroatian` NLS codepage module. It provides conversion data for Mac Croatian encoded filenames used by HFS-family filesystems.

## Important APIs and Data Structures
- `charset2uni[256]` maps Mac Croatian bytes to Unicode.
- Reverse lookup pages include `page00`, `page01`, `page02`, `page03`, `page20`, `page21`, `page22`, `page25`, and `pagef8`.
- `page_uni2charset[256]` maps Unicode high-byte values to the corresponding reverse page.
- `charset2lower[256]` and `charset2upper[256]` provide case conversion data.
- `struct nls_table table` names the charset `maccroatian` and provides callback pointers.

## Control Flow
The module registers its table in `init_nls_maccroatian()`. Conversion from Unicode to charset checks the output bound, selects a reverse lookup page, and emits a byte for exact nonzero mappings. Conversion from charset to Unicode indexes `charset2uni` and returns one Unicode character unless the result is `0x0000`. `exit_nls_maccroatian()` unregisters the table.

## Dependencies
It uses Linux module infrastructure, `<linux/nls.h>`, and errno values. Its Kconfig symbol is `CONFIG_NLS_MAC_CROATIAN`, and the Makefile builds `mac-croatian.o` when selected.

## Integration Points
The registered `maccroatian` charset is available to filesystem code through the NLS core. It is part of the Mac codepage family configured in `fs/nls/Kconfig`, primarily for HFS/HFS+ filename compatibility.

## Risks
The code assumes a one-byte output for every supported mapping and returns `-ENAMETOOLONG` if no output byte can be written. Missing mappings fail rather than falling back, which is correct for exact filename conversion but can surprise callers expecting substitution. Generated table updates must keep `charset2uni`, reverse pages, and case tables aligned.

## Test/Build Signals
Build with `CONFIG_NLS_MAC_CROATIAN=y` or `m` should produce `mac-croatian.o` or a module. Runtime checks include table registration under `maccroatian`, successful conversion of Croatian-specific letters such as `S/Z/C` variants represented in the table, and failure on unmapped code points.
