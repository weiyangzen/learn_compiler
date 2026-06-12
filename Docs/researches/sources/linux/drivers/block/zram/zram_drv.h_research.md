# Research: sources/linux/drivers/block/zram/zram_drv.h

## Purpose
`zram_drv.h` defines the core zram data model shared by the driver implementation: block-size constants, packed per-slot flag layout, statistics, and the main `struct zram` device container.

## Important APIs/data structures
- Size/layout constants:
  - `SECTORS_PER_PAGE_SHIFT`, `SECTORS_PER_PAGE`
  - `ZRAM_LOGICAL_BLOCK_SHIFT`, `ZRAM_LOGICAL_BLOCK_SIZE`
  - `ZRAM_SECTOR_PER_LOGICAL_BLOCK`
  - `ZRAM_FLAG_SHIFT`
- `enum zram_pageflags`: per-slot state bits such as `ZRAM_SAME`, `ZRAM_WB`, `ZRAM_PP_SLOT`, `ZRAM_HUGE`, `ZRAM_IDLE`, `ZRAM_INCOMPRESSIBLE`, and compressor-priority bits.
- `struct zram_table_entry`: per-page metadata with a handle, packed flags/size union, optional access-time field, and lockdep map.
- `struct zram_stats`: device counters for compressed size, I/O failures, same/huge pages, pages stored, max used pages, missed frees, and optional writeback counters.
- Compression topology constants:
  - `ZRAM_PRIMARY_COMP`
  - `ZRAM_SECONDARY_COMP`
  - `ZRAM_MAX_COMPS`
- `struct zram`: top-level per-device object containing the slot table, zsmalloc pool, compressor instances and params, disk object, semaphore, limits, stats, selected algorithms, claim flag, optional writeback state, and optional debugfs node.

## Control flow
- This header does not contain executable control flow, but its layout shapes nearly every runtime path in `zram_drv.c`.
- The packed `flags` field combines slot size and state bits, so helper functions in the C file must mask and shift consistently when reading/writing allocation state.
- Optional fields under `CONFIG_ZRAM_WRITEBACK` and `CONFIG_ZRAM_MEMORY_TRACKING` gate entire subsystems at compile time.
- Compression priority constants determine whether the driver supports only a primary compressor or a larger multi-compressor array.

## Dependencies
- Includes `<linux/rwsem.h>` for the device-level read/write semaphore.
- Includes `<linux/zsmalloc.h>` for compressed object pool handles.
- Includes local `"zcomp.h"` for compressor objects and parameter structures.

## Integration points
- Consumed directly by `zram_drv.c` for device initialization, I/O processing, stats export, writeback, and recompression.
- `struct zram` embeds kernel block-layer objects (`gendisk`) and writeback-facing block device/file references, making it the bridge between memory compression and block I/O.
- The optional `debugfs_dir` field ties the data model to memory-tracking debugfs support.

## Risks
- The packed flag/size representation is compact but brittle: adding flags without respecting `ZRAM_FLAG_SHIFT` would corrupt slot sizes.
- `ZRAM_COMP_PRIORITY_MASK` only allows two bits of priority, so multi-compressor expansion beyond four slots would require structural changes.
- Conditional members mean code must compile cleanly in several feature combinations; misuse of guarded fields would become build-time or subtle runtime bugs.

## Test/build signals
- The comment and macro contract explicitly rely on a `BUILD_BUG_ON()` in the implementation to validate flag packing.
- Build behavior changes materially with `CONFIG_ZRAM_WRITEBACK`, `CONFIG_ZRAM_MULTI_COMP`, and `CONFIG_ZRAM_MEMORY_TRACKING`.
- The header exposes clear size and stats fields that correspond to sysfs/debugfs outputs in the implementation, which serve as runtime validation signals for the data model.
