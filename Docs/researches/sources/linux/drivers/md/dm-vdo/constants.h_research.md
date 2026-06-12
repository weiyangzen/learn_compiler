# Research: sources/linux/drivers/md/dm-vdo/constants.h

## Purpose

This header centralizes fixed dm-vdo sizing and geometry constants. The values define block size, block-map layout, thread limits, journal defaults, slab limits, and resource caps shared across the VDO driver.

## Important APIs/Data Structures

- `VDO_BLOCK_SIZE`, `VDO_SECTORS_PER_BLOCK`, `VDO_SECTOR_SIZE`, and `VDO_ZERO_BLOCK` define the fundamental storage unit and reserved zero block.
- `VDO_BLOCK_MAP_ENTRIES_PER_PAGE`, `VDO_BLOCK_MAP_FLAT_PAGE_ORIGIN`, `VDO_BLOCK_MAP_TREE_HEIGHT`, and `DEFAULT_VDO_BLOCK_MAP_TREE_ROOT_COUNT` define block-map page geometry.
- `DEFAULT_VDO_RECOVERY_JOURNAL_SIZE`, `DEFAULT_VDO_SLAB_JOURNAL_SIZE`, and `RECOVERY_JOURNAL_STARTING_SEQUENCE_NUMBER` define default persistent journal sizing.
- `MAX_VDO_LOGICAL_ZONES`, `MAX_VDO_PHYSICAL_ZONES`, `MAXIMUM_VDO_THREADS`, and `MAXIMUM_VDO_USER_VIOS` bound concurrency and preallocated request resources.
- Slab sizing is bounded by `DEFAULT_VDO_SLAB_BLOCKS`, `MIN_VDO_SLAB_BLOCKS`, `MAX_VDO_SLAB_BLOCKS`, and `MAX_VDO_SLABS`.
- `MAXIMUM_SIMULTANEOUS_VDO_BLOCK_MAP_RESTORATION_READS` and `MAXIMUM_VDO_SLAB_SUMMARY_ENTRIES` cap recovery/rebuild scale.

## Control Flow

- This file has no runtime control flow; it provides compile-time enum constants.
- Consumers use these constants to size arrays, validate configuration, compute sector/block conversions, choose default queue counts, and lay out encoded metadata.
- The block-map tree height and entries-per-page determine how `block-map.c` computes tree slots and maximum logical addressability.

## Dependencies

- Includes `<linux/blkdev.h>` for `SECTOR_SHIFT`.
- Includes `types.h` for VDO-specific type context, though the constants themselves are plain enum values.
- Many neighboring files depend on this header indirectly through `data-vio.h` and `block-map.h`.

## Integration Points

- `data-vio.c` uses `VDO_BLOCK_SIZE`, `VDO_SECTORS_PER_BLOCK`, and `VDO_ZERO_BLOCK` for bio segmentation, partial I/O handling, zero reads, and allocation checks.
- `block-map.c` uses block-map geometry constants to compute page slots, tree height, page buffers, and cache allocation sizes.
- Admin/configuration code uses zone, thread, slab, journal, and VIO limits to validate or default device settings.
- Encoding code must agree with `VDO_BLOCK_MAP_ENTRIES_PER_PAGE` and `VDO_BLOCK_SIZE` for persistent metadata compatibility.

## Risks

- Changing any geometry constant can break on-disk compatibility unless matching encoding, format, and migration code is updated.
- `VDO_SECTORS_PER_BLOCK` assumes `VDO_BLOCK_SIZE` is a power-of-two multiple of the kernel sector size.
- Resource caps balance memory footprint and concurrency. Raising caps can increase allocation size substantially; lowering them can reject valid configurations or throttle workloads.
- `VDO_ZERO_BLOCK` being reserved is a cross-module invariant; treating PBN zero as allocatable would corrupt zero-block semantics.

## Test/Build Signals

- Build signal: constants are used in array bounds and `BUILD_BUG_ON` checks, so incompatible values can fail compilation.
- Runtime signal: configuration validation should reject values above maximum logical/physical zones, threads, slabs, or VIO counts.
- Behavioral signal: sector-to-block conversion, partial-bio detection, block-map page indexing, and zero-block handling should remain stable.
- Failure signal: metadata validation errors or impossible block-map indexes after a constant change suggest persistent geometry mismatch.
