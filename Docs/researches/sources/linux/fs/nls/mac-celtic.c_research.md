# Research: sources/linux/fs/nls/mac-celtic.c

## Purpose
This file implements the `macceltic` NLS codepage module. It provides generated translation tables and callback functions for converting between Mac Celtic single-byte filenames and Unicode.

## Important APIs and Data Structures
- `charset2uni[256]` maps each input byte to a Unicode `wchar_t`.
- `page00`, `page01`, `page03`, `page1e`, `page20`, `page21`, `page22`, `page25`, and `page26` are reverse-lookup pages from Unicode low bytes to Mac Celtic bytes.
- `page_uni2charset[256]` indexes the reverse pages by the high byte of the Unicode value.
- `charset2lower[256]` and `charset2upper[256]` are case-conversion tables supplied to the NLS core.
- `struct nls_table table` advertises charset name `macceltic` and the conversion callbacks.

## Control Flow
`module_init(init_nls_macceltic)` registers the NLS table with `register_nls()`. `uni2char()` checks output capacity, finds the reverse page for the Unicode high byte, and emits one byte if an exact mapping exists. `char2uni()` indexes `charset2uni` with the raw byte and returns one converted character unless the mapping is zero. `module_exit(exit_nls_macceltic)` unregisters the table.

## Dependencies
The module includes Linux module, kernel, string, NLS, and errno headers. It depends on the NLS core for `struct nls_table`, `register_nls()`, and `unregister_nls()`. Its table data is generated from Unicode Organization charset data and uses the dual BSD/GPL module license.

## Integration Points
`fs/nls/Kconfig` exposes `CONFIG_NLS_MAC_CELTIC`, and `fs/nls/Makefile` builds this file as `mac-celtic.o` when selected. HFS-family filesystem code can request the `macceltic` charset through the NLS core for filename conversion.

## Risks
The conversion is exact-only: unmapped Unicode values return `-EINVAL`, and byte values mapping to `0x0000` are rejected by `char2uni()`. Because zero is also the Unicode NUL value, callers must handle NUL/path termination separately. Generated table edits are risky unless regenerated consistently across forward, reverse, and case tables.

## Test/Build Signals
Build signals include enabling `CONFIG_NLS_MAC_CELTIC=y` or `m` and compiling `mac-celtic.o`. Runtime signals include successful `register_nls()` for `macceltic`, correct round-trip conversion for mapped Celtic characters, and `-EINVAL` for unmapped Unicode code points.
