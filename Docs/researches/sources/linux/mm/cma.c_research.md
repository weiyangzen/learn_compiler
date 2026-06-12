# Research: sources/linux/mm/cma.c

## Purpose

`cma.c` implements the Contiguous Memory Allocator core. It reserves CMA areas during early boot, activates those reservations into bitmap-backed movable pageblocks, allocates contiguous page ranges at runtime through migration/freezing, and releases them back to the CMA pool.

## Important APIs/Data Structures

- Global CMA registry: `cma_areas[MAX_CMA_AREAS]`, `cma_area_count`, and `totalcma_pages`.
- Public accessors: `cma_get_base()`, `cma_get_size()`, and exported `cma_get_name()`.
- Boot setup APIs: `cma_init_reserved_mem()`, `cma_declare_contiguous_nid()`, `cma_declare_contiguous_multi()`, `cma_reserve_pages_on_error()`, and `cma_reserve_early()`.
- Allocation APIs: `cma_alloc_frozen()`, `cma_alloc_frozen_compound()`, exported `cma_alloc()`, exported `cma_release()`, and `cma_release_frozen()`.
- Helpers use `struct cma` and `struct cma_memrange` from `cma.h`, including per-range bitmaps, `early_pfn`, `available_count`, `order_per_bit`, `lock`, and `alloc_mutex`.

## Control Flow

Boot-time declaration validates size, alignment, NUMA node, fixed placement, and memblock bounds. `__cma_declare_contiguous_nid()` reserves a single memblock range directly or by allocation, then creates a `struct cma` via `cma_init_reserved_mem()`. `cma_declare_contiguous_multi()` first tries the single-range path; on allocation failure, it selects the largest suitable free memblock ranges above 4 GiB, sorts the chosen ranges bottom-up, reserves enough combined memory, and stores multiple `cma_memrange` entries.

`cma_init_reserved_areas()` activates all registered areas at `core_initcall` time. Activation allocates range bitmaps, validates that each range does not cross zones, marks early-reserved chunks allocated in the bitmap, initializes remaining reserved pageblocks as CMA, and initializes locks. Activation failure frees bitmaps, optionally returns reserved pages to the buddy allocator, clears the area size, and decrements `totalcma_pages`.

Runtime allocation walks the CMA ranges and searches each bitmap for an aligned clear span. After marking bitmap bits and decrementing `available_count`, `cma_range_alloc()` calls `alloc_contig_frozen_range()` under `alloc_mutex`; on busy failure it clears the bitmap and retries. `cma_alloc()` turns frozen pages into refcounted pages. Release locates the owning range, validates refcounts for normal releases, calls `free_contig_frozen_range()`, clears bitmap bits, updates counters, and emits trace/sysfs accounting.

## Dependencies

The file depends on memblock boot allocation, pageblock initialization, zone validation, contiguous allocation/freeing helpers, KASAN tag reset, kmemleak physical ignore, VM event accounting, CMA tracepoints, and the local `internal.h` and `cma.h` definitions. Runtime allocation relies on page migration behavior inside `alloc_contig_frozen_range()`.

## Integration Points

Architecture and device-tree reserved-memory setup code call the boot declaration APIs. Device drivers and subsystems needing physically contiguous memory call `cma_alloc()` and `cma_release()`. Hugetlb or other early users can reserve from an inactive CMA area via `cma_reserve_early()`. Debugfs and sysfs code observe the global `cma_areas` registry and the accounting callbacks invoked here.

## Risks

`alloc_contig_range()` requires a range to stay within one zone, so `cma_validate_zones()` failure makes an area unusable. Multi-range CMA cannot satisfy requests larger than an individual range even when aggregate free space is sufficient. Bitmap accounting uses `order_per_bit`, so requests are rounded at bitmap granularity while `available_count` is page-granular. Early reservations are one-way and not locked because they assume single-threaded boot. Release callers must pass the exact CMA area and page count; otherwise range lookup fails or refcount warnings appear.

## Test/Build Signals

Build signals include `CONFIG_CMA`, memblock initialization, trace event generation from `trace/events/cma.h`, and availability of contiguous allocation helpers. Runtime signals include `CMA_ALLOC_SUCCESS`/`CMA_ALLOC_FAIL`, CMA tracepoints, ratelimited allocation failure logs, activation failure logs, and debug/sysfs counters. Useful tests cover fixed and movable reservations, multi-range fallback, zone-crossing rejection, early reservation before activation, alignment/order-per-bit behavior, busy allocation retry, and release of invalid or still-referenced pages.
