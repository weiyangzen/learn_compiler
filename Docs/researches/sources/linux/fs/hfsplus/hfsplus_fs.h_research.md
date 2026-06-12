# Research: sources/linux/fs/hfsplus/hfsplus_fs.h

## Purpose
Defines the in-memory HFS+ filesystem contract used by the driver: superblock state, inode-private state, B-tree state, finder/search helpers, mount flags, ioctl numbers, dirty-state helpers, prototypes, and small validation/time-conversion helpers. This header is the main integration surface between the HFS+ source files in this group.

## Important APIs/Data Structures
`struct hfsplus_sb_info` stores volume-header buffers, B-tree handles, allocation-file and hidden-directory inodes, NLS table, mount options, allocation geometry, mutable volume counters, delayed sync work, and RCU cleanup state. `struct hfsplus_inode_info` extends VFS inodes with fork extents, cached extents, resource-fork linkage, BSD flags, HFS+ creation time, subfolder counts, and per-inode dirty flags. `struct hfs_btree`, `struct hfs_bnode`, and `struct hfs_find_data` define the in-memory B-tree/search model used by catalog, extents, attributes, and allocation logic.

Key helper APIs include `HFSPLUS_SB()`, `HFSPLUS_I()`, `HFSPLUS_IS_RSRC()`, `hfsplus_mark_inode_dirty()`, `hfsplus_min_io_size()`, `hfsplus_cat_thread_size()`, `hfsplus_btree_lock_class()`, `is_bnode_offset_valid()`, `check_and_correct_requested_length()`, and the `hfsp_*` timestamp conversion macros. It also declares the public entry points implemented by this work item: inode operations, ioctl handling, option parsing, partition discovery, superblock commit/mount lifecycle, Unicode conversion/comparison, and the Unicode table arrays.

## Control Flow
The header itself has no runtime top-level flow, but it shapes driver flow by centralizing dirty flags and lock classes. Inode and superblock writeback set `HFSPLUS_I_*_DIRTY` and `HFSPLUS_SB_*` bits, then metadata sync paths consume those bits. B-tree users call through the `hfs_*` macro aliases, which map generic HFS helper names to HFS+ implementations. Timestamp helpers convert between HFS+ 1904-based on-disk values and Linux 1970-based `timespec64` values.

## Dependencies
Depends on Linux VFS, block-device, buffer-head, mutex, fs-context, workqueue, RCU, and NLS-facing types, plus raw HFS/HFS+ on-disk definitions via `hfsplus_raw.h`. The declared APIs also assume B-tree, catalog, extents, xattr, wrapper I/O, and Unicode implementation files exist in the HFS+ driver.

## Integration Points
`super.c` owns allocation and lifetime of `hfsplus_sb_info` and `hfsplus_inode_info`; `inode.c` reads and writes fork/catalog data through the structures declared here; `options.c` fills mount option fields and flags; `ioctl.c` updates volume-header finder info; `part_tbl.c` uses `hfsplus_min_io_size()` and wrapper I/O; `unicode.c` consumes `HFSPLUS_SB_NODECOMPOSE`, `HFSPLUS_SB_CASEFOLD`, and the exported Unicode tables.

## Risks
The header concentrates shared mutable state, so incorrect flag or lock use can corrupt catalog, extent, allocation, or volume-header metadata. `hfsplus_mark_inode_dirty()` deliberately marks both inode state and metadata-tree state; missing it can lose on-disk updates. The bnode length correction helpers log and clamp invalid accesses, but callers still need to treat a zero corrected length as failed validation. Timestamp conversion intentionally wraps old HFS+ dates into the 2040-2106 range, which is compatibility behavior rather than generic time handling.

## Test/Build Signals
Successful builds of the HFS+ driver validate the cross-file declarations, macro aliases, and inline helpers. Runtime signals include clean mount/unmount, fsync writing catalog/extents/allocation metadata, correct dentry hashing/comparison, and KUnit coverage of Unicode functions that consume the table declarations and mount flags.
