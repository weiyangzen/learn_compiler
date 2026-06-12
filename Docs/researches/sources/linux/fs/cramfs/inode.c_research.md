# Research: sources/linux/fs/cramfs/inode.c

## Purpose
This file implements the CramFS VFS interface: mounting, superblock validation, inode creation, directory iteration/lookup, compressed page reads, statfs, block-device reads, and optional direct-MTD mapping/mmap support.

## Important APIs/Data Structures
- `struct cramfs_sb_info` stores filesystem size, block/file counts, flags, and direct-mapped MTD address information.
- `cramino()` derives stable inode numbers from cramfs on-disk inode offsets.
- `read_buffers[]` is a small block-device read cache protected by `read_mutex`.
- `cramfs_aops`, `cramfs_directory_operations`, `cramfs_dir_inode_operations`, and `cramfs_ops` connect CramFS to VFS.

## Control Flow
Mounting enters `cramfs_get_tree()`, trying MTD first when enabled and then block-device mounting when enabled. The block path allocates `cramfs_sb_info`, invalidates read buffers, reads the superblock, validates magic, flags, root type, and root offset, then creates the root inode. The MTD path initially maps one page, validates the superblock, remaps the full image by discovered size, and finalizes the root.

Directory iteration reads aligned cramfs directory records, strips name padding, emits entries, and updates `ctx->pos`. Lookup scans entries, using sorted-directory flags for early exit, and creates inodes with `get_cramfs_inode()`.

`cramfs_read_folio()` reads a file block pointer, handles direct/uncompressed and legacy compressed block layouts, validates block lengths, copies uncompressed data or calls `cramfs_uncompress_block()`, zero-fills the rest of the page, and marks the folio complete.

## Dependencies
It depends on CramFS UAPI on-disk structs, VFS mount helpers, block-device page cache APIs, MTD point/unpoint APIs, zlib wrapper functions from `internal.h`/`uncompress.c`, and optional MMU/NOMMU mmap APIs.

## Integration Points
The filesystem registers as `"cramfs"` with `FS_REQUIRES_DEV`. MTD direct mapping can expose `cramfs_physmem_fops` for files whose blocks are uncompressed, direct, contiguous, and page-aligned.

## Risks
CramFS trusts compact on-disk metadata but validates key block sizes and root fields. Malformed images can trigger `-EIO` or failed folio reads. The global decompression stream and read buffers are serialized by `read_mutex`; removing that would race. Direct mmap must avoid mapping shared last pages containing unrelated image data.

## Test/Build Signals
Tests should mount valid and invalid images, check wrong endian/magic/feature rejection, list and lookup sorted and unsorted directories, read regular files and symlinks, cover holes and bad block sizes, exercise blockdev and MTD paths, and validate direct mmap fallback behavior.
