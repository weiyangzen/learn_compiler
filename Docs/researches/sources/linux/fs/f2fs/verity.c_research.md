# Research: sources/linux/fs/f2fs/verity.c

## Purpose

`verity.c` implements F2FS support for fs-verity. It stores the Merkle tree and fs-verity descriptor beyond the visible file size, beginning at the first 64 KiB boundary after `i_size`, and stores a small encrypted-data-safe xattr that points to the descriptor location.

## Important APIs and Data Structures

- `f2fs_verity_metadata_pos()` computes the hidden metadata start offset as `round_up(inode->i_size, 65536)`.
- `pagecache_read()` and `pagecache_write()` read and write metadata beyond `i_size` through the inode page cache and address-space operations.
- `struct fsverity_descriptor_location` is the F2FS verity xattr payload. It contains a version, descriptor size, and descriptor byte position.
- `f2fs_begin_enable_verity()` starts verity enablement by rejecting concurrent and atomic-file cases, initializing quotas, converting inline data, and setting `FI_VERITY_IN_PROGRESS`.
- `f2fs_end_enable_verity()` writes the descriptor, flushes data and metadata, stores the verity xattr, sets the verity inode flag, and clears in-progress state. On failure it truncates hidden metadata and may mark the filesystem for fsck.
- `f2fs_get_verity_descriptor()` reads and validates the xattr location, then returns or copies the descriptor.
- `f2fs_verityops` exports the `fsverity_operations` implementation to the VFS.

## Control Flow

When fs-verity enablement begins, F2FS prevents re-entry and disallows atomic files. Because the file is opened read-only for the ioctl, quota initialization is performed explicitly before inline data conversion. During the fs-verity core's metadata generation, `f2fs_write_merkle_tree_block()` writes Merkle blocks at offsets relative to the hidden 64 KiB-aligned metadata area.

At the end of enablement, `f2fs_end_enable_verity()` appends the descriptor after the Merkle tree, writes all file mapping pages, creates the `F2FS_XATTR_INDEX_VERITY` xattr named `F2FS_XATTR_NAME_VERITY`, then sets and persists the inode verity flag. If any step fails, the cleanup path takes the GC write semaphore, truncates cached and on-disk metadata beyond `i_size`, clears the in-progress flag, and reports truncate failure as a filesystem-check risk.

Descriptor lookup first reads the xattr, verifies the expected version and size, checks for overflow and maximum-file-bound violations, ensures the descriptor starts in the hidden metadata area, and then optionally reads the descriptor from the page cache. Merkle tree reads and readahead translate fs-verity page indexes by adding the hidden metadata page offset.

## Dependencies

This file depends on the Linux fs-verity API, page cache, address-space write operations, filemap writeback, inode flags, and xattr helpers. Within F2FS it depends on `f2fs_dquot_initialize()`, `f2fs_convert_inline_inode()`, inode flags, `f2fs_setxattr()`, `f2fs_getxattr()`, `f2fs_truncate()`, GC read/write semaphores, `f2fs_handle_error()`, and superblock error flags.

## Integration Points

- `super.c` assigns `sb->s_vop = &f2fs_verityops` when `CONFIG_FS_VERITY` is enabled.
- `xattr.h` provides the verity xattr index and name used to find descriptor metadata.
- The generic fs-verity layer calls the begin/end/read/readahead/write callbacks.
- F2FS encryption is an important design constraint: the descriptor is stored in file data rather than directly in xattrs so it is encrypted with the file.

## Risks

The hidden metadata area is beyond `i_size`, so all reads, writes, writeback, truncation, and GC interactions must preserve internal visibility while keeping metadata invisible to userspace. Crashes between writing metadata, writing the xattr, and setting the verity inode flag are sensitive; the code orders writeback before persisting the flag. Corrupt xattr contents can point outside the valid metadata region, so overflow and bounds checks are security-critical. Cleanup failures set `SBI_NEED_FSCK`, indicating possible stale hidden metadata.

## Test and Build Signals

Build signals require `CONFIG_FS_VERITY` and F2FS xattr support. Runtime signals include successful `FS_IOC_ENABLE_VERITY`, rejection for atomic files or concurrent enablement, correct fs-verity descriptor reads, Merkle page reads and readahead from the shifted metadata region, encrypted-file verity operation, and cleanup after failed enablement without leaving accessible data beyond `i_size`.
