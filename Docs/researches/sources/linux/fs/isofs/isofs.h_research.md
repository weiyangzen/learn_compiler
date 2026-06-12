# Research: sources/linux/fs/isofs/isofs.h

## Purpose
This private header defines shared isofs state, numeric decoding helpers, inode lookup wrappers, and cross-file declarations used by the ISO9660 implementation.

## Important APIs and Data Structures
`enum isofs_file_format` distinguishes normal, sparse, and compressed files. `struct iso_inode_info` stores block/offset identity, first extent, file format parameters, multi-section linkage, section size, and embedded VFS inode. `struct isofs_sb_info` stores volume geometry, mount options, Rock Ridge/Joliet state, permission overrides, ownership, and NLS table. Inline helpers include `ISOFS_SB`, `ISOFS_I`, `isonum_711/712/721/722/723/731/732/733`, `isofs_iget`, `isofs_iget_reloc`, `isofs_get_ino`, and `isofs_normalize_block_and_offset`.

## Control Flow
There is limited inline flow. Numeric helpers decode ISO little/big/both-endian fields, deliberately preferring little-endian values for broken mastering programs in `isonum_723` and `isonum_733`. `isofs_normalize_block_and_offset` rewrites directory identities to point at the `.` entry by using the directory extent and extended attribute length.

## Dependencies
The header depends on VFS, buffer-head, exportfs, ISO filesystem on-disk definitions, and unaligned access helpers.

## Integration Points
All isofs source files include this header for shared state and prototypes. NFS export, lookup, readdir, inode reading, Rock Ridge parsing, Joliet names, and compression all rely on the identity and geometry definitions here.

## Risks
The block/offset identity scheme is central to dcache consistency and NFS export. Numeric decoding choices affect compatibility with non-conforming discs. Any layout change to `iso_inode_info` must preserve `container_of` usage through `ISOFS_I`.

## Test and Build Signals
Build coverage comes from all isofs object files. Runtime signals include stable inode numbers from block/offset identity, correct directory normalization, and correct decoding of ISO descriptors and directory records on both endian-sensitive test images.
