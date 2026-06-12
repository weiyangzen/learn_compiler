# Research: sources/linux/drivers/md/dm-pcache/cache_dev.c

## Purpose
`cache_dev.c` initializes and manages the DAX-backed persistent cache device for pcache. It maps the cache device into kernel virtual memory, reads or formats the superblock, validates persistent metadata, and tracks free cache segments.

## Important APIs/Data Structures
Public functions are `cache_dev_start()`, `cache_dev_stop()`, `cache_dev_zero_range()`, and `cache_dev_get_empty_segment_id()`. Important private helpers include `cache_dev_dax_init()`, `build_vmap()`, `sb_read()`, `sb_write()`, `sb_init()`, `sb_validate()`, `cache_dev_init()`, and `cache_dev_exit()`. The file operates on `struct pcache_cache_dev` and `struct pcache_sb`.

## Control Flow
Startup initializes the segment mutex, maps the DAX device either through one contiguous `dax_direct_access()` mapping or a `vmap()` fallback, reads the superblock from the mapped region, formats it if magic is zero, validates magic/CRC/endian flags, allocates the segment bitmap, and writes the new superblock if formatting occurred. Stop frees the segment bitmap and unmaps vmap-backed mappings. Segment allocation finds and sets the next zero bit under `seg_lock`.

## Dependencies
This file depends on DAX direct access, block-device sizing, persistent-memory copy/flush primitives, CRC32C, vmalloc/vmap, Device Mapper device state, and layout constants from `cache_dev.h` and `pcache_internal.h`.

## Integration Points
The top-level pcache startup must call `cache_dev_start()` before `pcache_cache_start()` so cache metadata regions and segment counts are available. `cache.c` uses the mapped addresses and segment count. `cache_gc.c` and segment allocation use `cache_dev_get_empty_segment_id()` indirectly when creating a new cache segment.

## Risks
The listed source contains a duplicated `if (le64_to_cpu(sb.magic) == 0) {` line in `cache_dev_start()`, which appears to create unbalanced braces and would fail compilation if exact. DAX mapping requires valid PFNs; non-PFN DAX returns `-EOPNOTSUPP`. Formatting zeroes metadata areas, so accidental zero magic on an existing device would be destructive. Endian flags prevent cross-endian reuse.

## Test/Build Signals
Build should catch the duplicated condition/bracing issue. Runtime signals include successful mapping of contiguous and non-contiguous DAX devices, rejection of undersized devices, superblock CRC validation, endian mismatch rejection, segment bitmap allocation, and `-ENOSPC` when all segments are allocated.
