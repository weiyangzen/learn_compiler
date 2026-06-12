# Research: sources/linux/fs/nls/mac-gaelic.c

## Purpose
This file implements the `macgaelic` NLS codepage module. It provides generated conversion tables for Mac Gaelic single-byte filename encoding and registers them with the kernel NLS core.

## Important APIs and Data Structures
- `charset2uni[256]` maps encoded bytes to Unicode values, including Gaelic-specific Latin extensions and symbol characters.
- Reverse pages `page00`, `page01`, `page02`, `page1e`, `page20`, `page21`, `page22`, and `page26` map Unicode values back to codepage bytes.
- `page_uni2charset[256]` indexes reverse pages by Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` expose codepage-specific case conversion.
- `struct nls_table table` registers charset name `macgaelic`.

## Control Flow
At load time, `init_nls_macgaelic()` calls `register_nls()`. `uni2char()` checks that the caller supplied at least one output byte, locates a reverse page, and emits the exact mapped byte. `char2uni()` maps one raw byte to one Unicode value using `charset2uni`. On unload, `exit_nls_macgaelic()` unregisters the table.

## Dependencies
It includes Linux module, kernel, string, NLS, and errno headers. The build path is controlled by `CONFIG_NLS_MAC_GAELIC` in Kconfig and `mac-gaelic.o` in the NLS Makefile. It relies on the generic NLS core for registration and lookup.

## Integration Points
The `macgaelic` charset is available to filesystems through the NLS registry. The Kconfig help text positions it for Apple HFS-family partitions where filenames are stored in Mac codepages.

## Risks
The module performs exact conversion only; unmapped Unicode input fails with `-EINVAL`, and too-small output buffers fail with `-ENAMETOOLONG`. Any regeneration or manual update must preserve consistency between Unicode pages, forward table, and case tables. Case handling is table-driven and should be tested for Gaelic-specific letters.

## Test/Build Signals
Build with `CONFIG_NLS_MAC_GAELIC` enabled should compile and optionally produce a loadable module. Runtime checks include successful NLS registration for `macgaelic`, byte-to-Unicode conversion for Gaelic extended letters, reverse conversion for mapped Unicode values, and expected errors for unmapped characters.
