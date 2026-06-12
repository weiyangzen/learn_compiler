# Research: sources/linux/fs/btrfs/tests/free-space-tests.c

## Purpose
This file tests the in-memory Btrfs free-space cache, including extent-only entries, bitmap-only entries, mixed extent/bitmap removal, stealing contiguous bitmap space into extent entries, and byte-index ordering for allocation search.

## Important APIs/data structures
The entry point is `btrfs_test_free_space_cache(u32 sectorsize, u32 nodesize)`. Important helpers are `test_extents()`, `test_bitmaps()`, `test_bitmaps_and_extents()`, `test_steal_space_from_bitmap_to_extent()`, `test_bytes_index()`, `check_cache_empty()`, and `check_num_extents_and_bitmaps()`. The tests operate on `struct btrfs_block_group`, `struct btrfs_free_space_ctl`, and `struct btrfs_free_space`.

## Control flow
The entry point allocates dummy fs info, a dummy block group sized to cross bitmap boundaries, and a dummy extent-tree root. It then runs extent-only add/remove checks, bitmap-only full/middle/cross-bitmap removal checks, mixed extent/bitmap overlap removal checks, bitmap-to-extent stealing scenarios on both sides of an extent, and free-space byte-index ordering checks. Some tests replace `free_space_ctl->op` with custom `use_bitmap` functions to force bitmap paths.

## Dependencies
The tests depend on free-space cache production functions such as `btrfs_add_free_space()`, `btrfs_remove_free_space()`, `btrfs_find_space_for_alloc()`, `test_add_free_space_entry()`, `test_check_exists()`, and `btrfs_remove_free_space_cache()`. They also depend on dummy block group/root/fs setup and block-group size constants.

## Integration points
The free-space cache feeds block-group allocation decisions. These tests integrate allocator-facing lookup behavior with internal extent and bitmap representations, including cases where a large allocation should succeed only if adjacent bitmap space is consolidated into an extent entry.

## Risks
The file mutates `free_space_ctl->op` to force bitmap usage; failure paths before restoration could leave test state altered, though the scenarios normally restore before final cleanup. The expected counts for extent and bitmap entries are tightly coupled to internal representation decisions. The large bitmap geometry depends on PAGE_SIZE and sectorsize.

## Test/build signals
Success is zero return from `btrfs_test_free_space_cache()`. Failures report lingering space, missing expected regions, wrong extent/bitmap counts, failed allocations, wrong allocation offsets, or incorrect byte-index ordering. Allocation failure in dummy block-group setup currently returns zero after logging, which is a notable harness behavior.
