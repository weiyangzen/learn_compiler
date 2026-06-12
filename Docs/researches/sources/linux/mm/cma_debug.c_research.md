# Research: sources/linux/mm/cma_debug.c

## Purpose

`cma_debug.c` provides a debugfs interface for inspecting and manually exercising CMA areas. It exposes counters, per-range bitmaps, and write-only allocation/free controls for test and diagnostic use.

## Important APIs/Data Structures

- `struct cma_mem` records debugfs-triggered allocations as an hlist node, first page pointer, and page count.
- Debugfs attributes include `alloc`, `free`, `count`, `order_per_bit`, `used`, `maxchunk`, and per-range `base_pfn` and `bitmap`.
- `cma_alloc_mem()` and `cma_free_mem()` allocate/release test pages through the normal `cma_alloc()` and `cma_release()` APIs.
- `cma_maxchunk_get()` scans each range bitmap for the largest clear bit run and reports it in pages.

## Control Flow

At `late_initcall`, `cma_debugfs_init()` creates `/sys/kernel/debug/cma` and adds one directory per registered CMA area. Each directory gets read-only files for static and live state plus write-only files that allocate or free a requested number of pages.

Manual allocations allocate a `struct cma_mem`, call `cma_alloc(cma, count, 0, false)`, and push the allocation onto `cma->mem_head`. Manual frees pop tracked allocations and release whole allocations until the requested count is satisfied. Partial release is supported only when `order_per_bit == 0`; otherwise the allocation is returned to the list and a debug message is emitted.

## Dependencies

The file depends on debugfs, slab allocation, hlist utilities, CMA core APIs, `struct cma` internals from `cma.h`, and bitmap iteration helpers. It is built only when CMA debugfs support is enabled.

## Integration Points

The debugfs interface consumes `cma_areas` and `cma_area_count` after CMA activation. It uses the same allocation/release path as real CMA users, so it can be used to reproduce allocation failures, observe fragmentation through `maxchunk`, and inspect exact bitmap state by range.

## Risks

The manual allocation list only tracks allocations made through this debugfs interface, not all CMA users. Partial frees with nonzero `order_per_bit` are intentionally rejected, which can surprise tests that write arbitrary page counts. The bitmap is exposed as a `u32` array view of an `unsigned long` bitmap, so consumers must treat it as diagnostic output rather than a stable ABI. Debugfs writes can perturb CMA availability on a live system.

## Test/Build Signals

Build signals include `CONFIG_CMA_DEBUGFS`, debugfs availability, and successful references to CMA internals. Runtime checks include presence of per-area debugfs directories, successful write/read cycles through `alloc` and `free`, correct changes in `used` and `maxchunk`, valid per-range `bitmap` files, and no leaks in the tracked `cma_mem` list after freeing allocations.
