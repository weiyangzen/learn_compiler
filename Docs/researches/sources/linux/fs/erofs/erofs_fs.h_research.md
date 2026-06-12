# Research: sources/linux/fs/erofs/erofs_fs.h

## Purpose
This header defines the EROFS on-disk format: superblock, inode layouts, xattr records, chunk indexes, directory entries, compression metadata, feature bits, and compile-time layout assertions.

## Important APIs/Data Structures
Key structures include `struct erofs_super_block`, `struct erofs_inode_compact`, `struct erofs_inode_extended`, `struct erofs_xattr_ibody_header`, `struct erofs_xattr_entry`, `struct erofs_inode_chunk_index`, `struct erofs_dirent`, `struct z_erofs_map_header`, `struct z_erofs_lcluster_index`, and `struct z_erofs_extent`. It defines feature flags, inode datalayout enums, chunk format bits, compression algorithm ids, pcluster limits, and helper functions such as `erofs_inode_is_data_compressed`.

## Control Flow
The header has no runtime control flow except small inline helpers and `erofs_check_ondisk_layout_definitions`, which uses `BUILD_BUG_ON` assertions to enforce exact structure sizes and layout properties at compile time.

## Dependencies
It depends on endian-aware integer types and kernel bit/rounding macros supplied by including contexts. It is consumed by both internal runtime code and format-parsing logic.

## Integration Points
All EROFS code uses this header as the authoritative on-disk contract. `internal.h` embeds these definitions into inode and superblock runtime state, while decompressor code reads compression config structures defined here.

## Risks
Any structure layout change can break filesystem compatibility. Some feature bit values intentionally alias older or related meanings, so readers must interpret them in the correct context. 48-bit fields and metabox NID encoding require careful conversion to avoid truncation.

## Test/Build Signals
Build signals include successful layout assertions. Runtime tests should mount images using compact and extended inodes, chunked files, xattrs, device tables, 48-bit fields, metabox metadata, and all supported compression config records.
