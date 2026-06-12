# Research: sources/linux/drivers/md/dm-pcache/cache_dev.h

## Purpose
`cache_dev.h` defines the persistent cache-device layout, superblock format, cache-device state, and public functions for DAX cache-device management.

## Important APIs/Data Structures
Constants define the on-device layout: superblock, cache-info copies, cache-control region, segment-info region, segment data offset, minimum cache-device size, and 16 MiB segment size. Macros compute mapped addresses such as `CACHE_DEV_SB()`, `CACHE_DEV_CACHE_INFO()`, `CACHE_DEV_CACHE_CTRL()`, and `CACHE_DEV_SEGMENT()`. `struct pcache_sb` stores CRC, flags, magic, and segment count. `struct pcache_cache_dev` stores flags, segment count, virtual mapping, DAX mapping mode, `dm_dev`, segment mutex, and segment bitmap.

## Control Flow
Callers start the cache device to establish the mapping and segment bitmap, use layout macros to access persistent metadata and segments, allocate segment IDs through `cache_dev_get_empty_segment_id()`, zero persistent ranges with `cache_dev_zero_range()`, and stop the device to release resources.

## Dependencies
The header includes Linux device and Device Mapper headers plus `pcache_internal.h` for size constants and metadata helpers. Its layout is consumed by `cache_dev.c`, `cache.c`, cache segment code, key replay, and GC.

## Integration Points
This header is the contract between low-level DAX mapping and higher-level cache metadata. The cache-info and cache-control offsets are directly used by `cache.c` for persistent cache state, while segment address macros are used by segment and data-copy code.

## Risks
The macros assume `cache_dev->mapping` is a byte-addressable pointer, but it is declared `void *`; pointer arithmetic on `void *` is a compiler extension. Layout constants are persistent-format contracts and cannot change without migration logic. Segment count derives from device size and must match persisted metadata.

## Test/Build Signals
Build validation ensures all layout macros type-check under the kernel compiler. Runtime tests should verify mapped address offsets, superblock location, segment count for a known DAX size, segment allocation boundaries, and zero-range persistence.
