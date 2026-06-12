# Research: sources/linux/fs/xfs/libxfs/xfs_dir2_sf.c

## Purpose

`xfs_dir2_sf.c` implements XFS shortform directory support. Shortform directories store their contents directly in the inode data fork, using compact variable-length entries for small directories. The file provides accessors, verification, create/add/lookup/remove/replace operations, conversion from block format to shortform, and conversion between 4-byte and 8-byte inode-number encodings.

## Important APIs And Data Structures

- `xfs_dir2_sf_entsize` and `xfs_dir2_sf_nextentry` compute variable entry sizes and iteration.
- `xfs_dir2_sf_get_ino`, `xfs_dir2_sf_put_ino`, `xfs_dir2_sf_get_parent_ino`, and `xfs_dir2_sf_put_parent_ino` read and write unaligned 4-byte or 8-byte inode numbers.
- `xfs_dir2_sf_get_ftype` and `xfs_dir2_sf_put_ftype` handle optional filetype bytes.
- `xfs_dir2_block_sfsize` determines whether a block directory can fit in shortform and builds the target shortform header.
- `xfs_dir2_block_to_sf` converts a block-format directory into local inode data.
- `xfs_dir2_sf_addname`, `xfs_dir2_sf_lookup`, `xfs_dir2_sf_removename`, `xfs_dir2_sf_replace`, and `xfs_dir2_sf_create` are the main operations.
- `xfs_dir2_sf_verify` validates an inline directory independently of debug-only checks.
- `xfs_dir2_sf_toino4` and `xfs_dir2_sf_toino8` rebuild the local directory when inode-number width changes.

The central on-disk structures are `xfs_dir2_sf_hdr` and `xfs_dir2_sf_entry`, both stored in the inode literal data area.

## Control Flow

Creation converts an empty extent-format data fork to local format if needed, allocates only the shortform header, records the parent inode, initializes counts, updates `i_disk_size`, and logs inode core/data.

Lookup handles `.` and `..` specially, then linearly scans shortform entries, using directory comparison helpers to return exact matches immediately and preserve the first case-insensitive match for lookup callers that allow it.

Add computes the increase in local data size, including any required conversion from 4-byte to 8-byte inode numbers. `xfs_dir2_sf_addname_pick` determines whether the new entry fits, whether it can be appended using the easy path, or whether it must be inserted into an offset hole using the hard path. If it cannot remain shortform, the code converts to block format and delegates to block add. Easy add grows local data and writes at the end; hard add copies old data aside, rebuilds local data around the insertion point, and preserves sorted data offsets.

Remove scans for an exact entry, memmoves trailing entries down, shrinks the local fork, updates `count`, and potentially converts back to 4-byte inode numbers if the last large inode number was removed.

Replace may need to convert to block format if switching to 8-byte inode numbers would exceed local fork capacity. Otherwise it updates `..` or a named entry, adjusts `i8count`, possibly rebuilds to 4-byte or 8-byte encoding, and logs inode data.

Block-to-shortform conversion first builds a temporary local-format buffer, skips `.` and encodes `..` as the parent field, copies normal block entries with their data offsets, shrinks away the block, installs local fork data, and logs the inode.

## Dependencies

The file depends on inode local-fork reallocation, transaction inode logging, directory geometry, block-format data helpers, shortform-to-block conversion from outside this file, name comparison APIs, and tracing. It uses unaligned endian accessors because inode numbers are packed behind variable-length names and optional filetype bytes.

## Integration Points

Shortform is the smallest directory representation and converts to block format when size or offset constraints exceed local capacity. Block and exchange-mapping code can convert block directories back to shortform via `xfs_dir2_block_sfsize` and `xfs_dir2_block_to_sf`. The verifier is used by inode-format validation to decide whether local directory contents are sane.

## Risks

The most sensitive risk is variable-length layout: filetype presence, inode-number width, name length, and unaligned storage all affect entry boundaries. The `i8count` field must include both parent and entries with large inode numbers; mistakes can make every subsequent entry decode incorrectly. Add-path offset selection must guarantee that the shortform representation can still convert to block form later. Conversion paths allocate temporary buffers and rebuild local data, so failure handling and logging must preserve inode consistency.

## Test And Build Signals

Build signals include matching prototypes for block conversion and shortform accessors. Runtime signals should cover creation, exact and case-insensitive lookup, add/remove/replace of entries around inode-number width transitions, conversion to block on growth, conversion from block on shrink, filetype-enabled filesystems, and verifier rejection of malformed local data. Boundary tests should include maximum local fork size, zero-length names, non-monotonic offsets, invalid inode numbers, and exact local-to-block fit limits.
