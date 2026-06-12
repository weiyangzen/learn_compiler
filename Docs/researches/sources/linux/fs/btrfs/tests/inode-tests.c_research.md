# Research: sources/linux/fs/btrfs/tests/inode-tests.c

## Purpose
This file tests inode extent lookup and delalloc extent accounting. It builds synthetic file extent items to exercise `btrfs_get_extent()` over inline, hole, regular, preallocated, partially written prealloc, compressed, split compressed, and missing-item hole cases.

## Important APIs/data structures
The public entry point is `btrfs_test_inodes(u32 sectorsize, u32 nodesize)`. Important helpers include `insert_extent()`, `insert_inode_item_key()`, `setup_file_extents()`, `test_btrfs_get_extent()`, `test_hole_first()`, and `test_extent_accounting()`. The file uses `struct btrfs_file_extent_item`, `struct extent_map`, dummy roots/leaves, and inode I/O tree state.

## Control flow
`setup_file_extents()` inserts a dense synthetic map of file extents into a dummy leaf. `test_btrfs_get_extent()` first verifies an empty tree returns a hole, then walks the synthetic map and checks returned extent map start, length, disk address, offset, flags, and compression. `test_hole_first()` verifies a leading hole before the first real file extent. `test_extent_accounting()` manipulates `EXTENT_DELALLOC` and `EXTENT_DELALLOC_NEW` bits across max-extent-size boundaries and holes, checking `outstanding_extents` after every set/clear operation.

## Dependencies
The tests depend on Btrfs inode and ctree code, extent I/O tree bit operations, compression flag definitions, extent-map helpers, dummy fs/root/inode allocation, and extent-buffer item insertion/accessors.

## Integration points
`btrfs_get_extent()` feeds read/write mapping decisions, while outstanding extent accounting affects delayed allocation and reservation behavior. This file integrates synthetic on-disk file extent items with inode extent-map generation and in-memory delalloc accounting.

## Risks
Expected values are tightly coupled to the synthetic map in `setup_file_extents()` and to current `btrfs_get_extent()` behavior, including a noted expectation that hole length is based on actual hole coverage rather than the larger request. Global flag variables are ORed in the entry point and persist across repeated runs. The tests do not perform real I/O or page reads for inline data.

## Test/build signals
Success is zero return from `btrfs_test_inodes()`. Failures report mismatched extent map kind, range, flags, offset, block start, compression type, or outstanding extent count. Cleanup clears delalloc bits on error to avoid leaked accounting state.
