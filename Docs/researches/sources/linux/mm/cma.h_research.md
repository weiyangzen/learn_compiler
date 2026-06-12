# Research: sources/linux/mm/cma.h

## Purpose

`cma.h` defines the internal data model shared by the CMA core, debugfs, and sysfs support files. It is not the public CMA allocation API; it exposes the in-kernel representation of CMA areas, ranges, flags, and optional observability state.

## Important APIs/Data Structures

- `struct cma_kobject` links a sysfs `kobject` back to a `struct cma`.
- `struct cma_memrange` describes one physical CMA range with `base_pfn`, `count`, and a union of boot-time `early_pfn` or runtime bitmap pointer.
- `CMA_MAX_RANGES` caps multi-range CMA areas at eight ranges.
- `struct cma` tracks total and available pages, bitmap order, locks, name, ranges, optional debugfs/sysfs state, flags, and NUMA node.
- `enum cma_flags` records activation, zone-validation, and activation-error behavior.
- `cma_bitmap_maxno()` converts a range page count into bitmap bit count.
- Sysfs accounting functions are declared when `CONFIG_CMA_SYSFS` is enabled and compiled to no-op inline stubs otherwise.

## Control Flow

During boot, each range uses `early_pfn` to track bottom-up early reservations before runtime bitmaps are allocated. During activation, `cma.c` replaces that union member with `bitmap` and initializes per-area locks and optional debug lists. Runtime allocation and release operate on `ranges[]`, `lock`, `alloc_mutex`, and `available_count`; debugfs and sysfs read the same structure to expose state.

## Dependencies

The header depends on `linux/debugfs.h` and `linux/kobject.h` for optional instrumentation fields. It also depends on public CMA constants such as `MAX_CMA_AREAS`, `CMA_MAX_NAME`, and config symbols supplied elsewhere in the kernel tree.

## Integration Points

`cma.c`, `cma_debug.c`, and `cma_sysfs.c` include this header. Other internal MM code can inspect `cma_areas` and iterate using the public functions implemented in `cma.c`. The optional sysfs accounting declarations let `cma.c` call accounting helpers without scattering `#ifdef` logic around allocation and release paths.

## Risks

The `early_pfn` and `bitmap` union requires strict phase discipline: code must not read the wrong member before or after activation. `available_count` is shared with sysfs readers but updated under CMA locking in allocation/release paths; readers that do not lock may observe transient values. Multi-range support changes assumptions for callers that expect `cma_get_base()` or a single contiguous physical span.

## Test/Build Signals

Build coverage comes from compiling CMA with and without `CONFIG_CMA_DEBUGFS` and `CONFIG_CMA_SYSFS`. Functional signals include successful activation of single-range and multi-range areas, correct bitmap sizes from `cma_bitmap_maxno()`, no misuse of the union across activation, and no unresolved sysfs accounting symbols when sysfs support is disabled.
