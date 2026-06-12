# Research: sources/linux/fs/hfs/trans.c

## Purpose
Converts filenames between HFS on-disk Macintosh strings and Linux-visible names, including separator character mangling and optional NLS recoding.

## Important APIs/Data Structures
`hfs_mac2asc()` converts `struct hfs_name` to a Linux filename buffer. `hfs_asc2mac()` converts a `struct qstr` into an HFS Pascal-style name. Uses mount-selected `nls_disk` and `nls_io` tables, `HFS_NAMELEN`, and `HFS_MAX_NAMELEN`.

## Control Flow
Mac-to-ASCII bounds source length, optionally converts disk bytes to Unicode and Unicode to I/O charset, maps `/` to `:`, substitutes `?` on conversion errors, and returns output length. ASCII-to-Mac optionally converts I/O charset to Unicode and disk charset, maps `:` to `/`, truncates to HFS name capacity, stores the length byte, and zero-fills remaining name bytes.

## Dependencies
Uses Linux NLS APIs and HFS superblock NLS configuration from mount options. Called by catalog key building and directory iteration.

## Integration Points
Bridges VFS names in `dir.c`/`catalog.c` with HFS catalog key names. Works with `string.c` because catalog comparisons happen after names are encoded into HFS bytes.

## Risks
Unsupported characters are lossy and become `?`. Long names are truncated to classic HFS limits. Separator mangling is simple and may surprise users when names contain `:` or `/` equivalents.

## Test/Build Signals
No direct unit tests. Validate by creating/listing names with and without `codepage=` and `iocharset=` mount options, including separator characters and non-ASCII names.
