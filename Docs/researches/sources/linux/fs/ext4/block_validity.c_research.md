# Research: sources/linux/fs/ext4/block_validity.c

## Purpose
This file builds and queries an RCU-protected red-black tree of ext4 system zones: block ranges reserved for filesystem metadata that ordinary inode data must not reference. It prevents metadata blocks from being accepted as file or directory data blocks.

## Important APIs and Data Structures
- `struct ext4_system_zone` stores a system block range, owner inode number for special reserved inodes, and an rb-tree node.
- `ext4_init_system_zone()` and `ext4_exit_system_zone()` manage the slab cache for system-zone entries.
- `add_system_zone()` inserts non-overlapping ranges and merges adjacent ranges from the same owner.
- `ext4_setup_system_zone()` builds the full metadata range tree for a mounted filesystem.
- `ext4_release_system_zone()` removes the tree with RCU grace-period cleanup.
- `ext4_sb_block_valid()`, `ext4_inode_block_valid()`, and `ext4_check_blockref()` validate block ranges and block reference arrays.

## Control Flow
Mount-time setup allocates a fresh `ext4_system_blocks` tree, adds base metadata blocks, block bitmaps, inode bitmaps, and inode tables for each group, and optionally protects the internal journal inode's mapped blocks. Once complete, it publishes the tree with `rcu_assign_pointer()`. Validation checks reject blocks before first data block, past the filesystem end, wraparound ranges, and ranges overlapping the system-zone tree unless the overlap belongs to the same reserved inode.

## Dependencies
The file depends on ext4 geometry helpers, group descriptors, inode mapping through `ext4_map_blocks()`, journal inode state, RCU, rbtrees, slab caches, buffer-head-adjacent metadata definitions, and ext4 error reporting.

## Integration Points
Block mapping and indirect-block verification paths call `ext4_inode_block_valid()` or `ext4_check_blockref()` before trusting block references. Mount and remount paths call setup/release when block validity checking is enabled or disabled.

## Risks
The tree is read under RCU while mount/remount code may replace or release it, so publication and cleanup ordering are critical. Overlap detection must distinguish corruption from valid reserved-inode ownership, especially for internal journal blocks. Missing a metadata range can allow data writes over filesystem metadata.

## Test and Build Signals
Build with ext4 core. Runtime tests should mount with block validity enabled, validate filesystems with internal journals, exercise remount enabling/disabling validity checks, and inject block references to bitmaps, inode tables, group descriptors, and out-of-range blocks to confirm `-EFSCORRUPTED` reporting.
