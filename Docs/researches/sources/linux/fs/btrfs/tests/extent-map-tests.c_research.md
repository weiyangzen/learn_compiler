# Research: sources/linux/fs/btrfs/tests/extent-map-tests.c

## Purpose
This file tests Btrfs extent-map insertion, overlap handling, cache dropping and splitting, pinned extent behavior, compressed extent adjustment, and reverse mapping from physical to logical addresses.

## Important APIs/data structures
The public entry point is `btrfs_test_extent_map()`. Local helpers include `free_extent_map_tree()`, `test_case_1()` through `test_case_8()`, `add_compressed_extent()`, `validate_range()`, and `test_rmap_block()`. Important data structures are `struct extent_map_tree`, `struct extent_map`, `struct extent_range`, `struct rmap_test_vector`, and `struct btrfs_chunk_map`.

## Control flow
The entry point creates a 4K dummy fs info regardless of page size, then allocates a test inode/root. Cases 1 and 2 simulate `-EEXIST` handling for overlapping direct I/O reads and inline extents. Cases 3 and 4 simulate concurrent buffered/direct write and read interactions where existing extent maps cover only part of a larger incoming map. Case 5 drops selected ranges from compressed maps and validates exact post-drop map layout. Case 6 verifies `btrfs_add_extent_mapping()` behavior between adjacent unmerged maps. Case 7 verifies `btrfs_drop_extent_map_range(..., skip_pinned=true)` preserves pinned extents and splits later maps correctly. Case 8 verifies compressed extent offset adjustment when the added map is partially overlapped. Rmap tests add chunk maps and call `btrfs_rmap_block()`.

## Dependencies
The file depends on extent-map tree code, inode extent tree locking, dummy fs/root/inode helpers, chunk map allocation/insertion/removal, dummy device allocation, and block-group/volume definitions. Debug builds additionally check extent-map refcounts during cleanup.

## Integration points
Extent maps are used by read, write, direct I/O, compression, encoded writes, cache invalidation, and physical-to-logical mapping. These tests integrate the extent-map tree with dummy inode state and mapping-tree state without real disk I/O.

## Risks
Several cases encode concurrency scenarios sequentially, so they validate conflict-resolution outcomes but not actual racing. Many constants assume 4K block geometry, and the entry point deliberately fixes sectorsize/nodesize to 4K. Refcount cleanup under `CONFIG_BTRFS_DEBUG` can expose leaks that are otherwise silent.

## Test/build signals
Success is zero return from `btrfs_test_extent_map()`. Failures report wrong returned extent map ranges, offsets, block starts, lengths, unexpected mappings, or rmap results. The rmap portion also checks stripe length and mapped logical address count.
