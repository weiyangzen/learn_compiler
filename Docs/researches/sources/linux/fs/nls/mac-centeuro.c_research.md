# Research: sources/linux/fs/nls/mac-centeuro.c

## Purpose
This file implements the `maccenteuro` NLS codepage module for Mac Central European filename encoding. It supplies generated single-byte-to-Unicode and Unicode-to-single-byte mappings.

## Important APIs and Data Structures
- `charset2uni[256]` is the byte-to-Unicode map.
- Reverse pages `page00`, `page01`, `page02`, `page20`, `page21`, `page22`, and `page25` map Unicode code points back to Mac Central European bytes.
- `page_uni2charset[256]` selects the reverse page by Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` provide case folding data to the NLS core.
- `struct nls_table table` registers charset name `maccenteuro`.

## Control Flow
At module load, `init_nls_maccenteuro()` registers the table. `uni2char()` validates `boundlen`, looks up the Unicode high-byte page, and writes the mapped byte when the page entry is nonzero. `char2uni()` performs direct table lookup from the input byte and rejects zero mappings. Module unload calls `unregister_nls()`.

## Dependencies
The file depends on standard Linux module and NLS headers plus errno definitions. It is built through `CONFIG_NLS_MAC_CENTEURO` and linked against the NLS core that owns table registration and lookup.

## Integration Points
`Kconfig` presents the option as `Codepage maccenteuro`, and the NLS Makefile maps it to `mac-centeuro.o`. HFS-family filesystems can use the registered `maccenteuro` table to interpret filenames stored on Mac partitions.

## Risks
The table contains only exact mappings, so visually related but non-identical Unicode characters do not transliterate and instead fail with `-EINVAL`. The reverse lookup uses `0x00` as "no mapping", which means Unicode NUL is not represented as a normal character. Table consistency is critical because forward and reverse mappings are hand-consumed by generic NLS code.

## Test/Build Signals
Useful signals are successful builds for `CONFIG_NLS_MAC_CENTEURO`, module load/unload without registration errors, lookup of charset `maccenteuro`, and round-trip tests for Central European characters such as accented Latin letters present in the table.
