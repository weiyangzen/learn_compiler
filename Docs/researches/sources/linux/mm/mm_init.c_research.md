# Research: sources/linux/mm/mm_init.c

## Purpose

`mm_init.c` performs early and late memory-management initialization. It verifies debug memory layouts, parses memory-zone boot parameters, computes zone boundaries including `ZONE_MOVABLE`, initializes `struct page` metadata, sets up NUMA node and zone data, supports deferred struct-page initialization, initializes ZONE_DEVICE memmaps, configures memory hardening/debug static keys, reports memory layout, and starts the core allocator initialization sequence.

## Important APIs and Data Structures

- Global exports include `high_memory`, `zero_page_pfn`, `empty_zero_page`/`__zero_page` where applicable, and non-NUMA `max_mapnr`/`mem_map`.
- Boot parameters: `mminit_loglevel`, `kernelcore=`, `movablecore=`, `hashdist=`, `init_on_alloc=`, `init_on_free=`, and `check_pages=`.
- Zone layout state includes `arch_zone_lowest_possible_pfn[]`, `arch_zone_highest_possible_pfn[]`, `zone_movable_pfn[]`, `required_kernelcore`, `required_movablecore`, and page counters `nr_kernel_pages`/`nr_all_pages`.
- `__init_single_page()`, `memmap_init_range()`, `memmap_init()`, and `memmap_init_zone_device()` initialize `struct page` metadata.
- `free_area_init()`, `free_area_init_node()`, `free_area_init_core()`, `init_currently_empty_zone()`, and `free_area_init_core_hotplug()` initialize pgdat/zone structures.
- `alloc_large_system_hash()` provides early/late allocation for large kernel hash tables.
- `mm_core_init_early()` and `mm_core_init()` are the high-level entry points.

## Control Flow

Early boot records command-line choices for kernelcore, movablecore, memory initialization hardening, and debugging. `mm_core_init_early()` reserves hugetlb CMA/bootmem and then calls `free_area_init()`. `free_area_init()` asks the architecture for zone limits, initializes sparse memory, computes possible zone PFN ranges, calculates `ZONE_MOVABLE` starts per node, prints zone and node ranges, initializes pageblock order and node IDs, then initializes every pgdat through `free_area_init_node()`.

Each node setup computes its PFN range from memblock, calculates zone spanned/present pages with absent-hole accounting, allocates the node memmap for flatmem, marks deferred initialization ranges, initializes pgdat internals, zone internals, free lists, pageblock flag storage, and LRU-generation pgdat state. After node structures are ready, `free_area_init()` performs late sparse vmemmap per-node work, computes kernel/all page totals, initializes memmap entries for present memory and unavailable holes, fixes NUMA hash distribution, and sets `high_memory`.

`memmap_init_range()` initializes individual `struct page` objects, marks hotplug or device pages reserved/offline where appropriate, initializes aligned pageblocks to the requested migratetype, and can stop early when deferred struct-page initialization is enabled. Deferred initialization later runs in `page_alloc_init_late()` by starting per-node `deferred_init_memmap()` kernel threads, partitioning work through padata, initializing/freing page chunks, disabling on-demand deferred growth, and then printing memory information.

`mm_core_init()` performs architecture preinit, zero-page setup, zonelist building, CPU hotplug page allocator setup, allocation tagging, page extension initialization, hardening/debug static-key setup, KFENCE metadata allocation, memory auto-init reporting, KMSAN shadow initialization, and stack depot early initialization.

## Dependencies

This file depends on memblock, sparse/flat memory models, NUMA node state, page allocator internals, zones and pageblocks, memory hotplug, deferred page init, padata multithreading, hugetlb/CMA, ZONE_DEVICE and dev_pagemap, page extension, KFENCE, KMSAN, stack depot, page poisoning/debug pagealloc, vmstat, buffer cache initialization, and architecture hooks such as `arch_zone_limits_init()` and weak `arch_mm_preinit()`.

## Integration Points

- Architecture setup supplies zone PFN limits and may override weak memory hooks.
- Memblock provides the authoritative early physical memory map and allocation service.
- Page allocator, compaction, CMA, hugetlb, hotplug, sparsemem/vmemmap, and ZONE_DEVICE all rely on initialized zones and `struct page` state from this file.
- Sysfs receives the top-level `mm` kobject from `mm_sysfs_init()`.
- Memory hotplug reuses `free_area_init_core_hotplug()` and `memmap_init_range()` in hotplug context.
- Large hash users call `alloc_large_system_hash()` during boot or later initialization.

## Risks

The largest risks are off-by-one PFN boundaries, zone overlap, absent-page accounting errors, and initializing unavailable or mirrored memory with the wrong zone. Deferred struct-page initialization must leave enough low-zone pages ready for constrained allocations and must not let early users touch uninitialized pages. ZONE_DEVICE initialization is type-sensitive because page refcounts, `pgmap`, compound vmemmap optimization, and reserved state differ by device memory type. Debug/hardening static keys have precedence rules, especially page poisoning versus init-on-alloc/free. Boot-time assumptions differ across sparsemem, flatmem, highmem, NUMA, memory hotplug, and architecture-specific zone ordering.

## Test and Build Signals

Build coverage should include NUMA and non-NUMA, SPARSEMEM and FLATMEM where supported, HIGHMEM, MEMORY_HOTPLUG, ZONE_DEVICE, DEFERRED_STRUCT_PAGE_INIT, CMA, HUGETLB, DEBUG_MEMORY_INIT, PAGE_POISONING, DEBUG_PAGEALLOC, KMSAN, KFENCE, and INIT_ON_ALLOC/FREE. Runtime signals include boot logs for zone ranges, movable zone starts, early node ranges, deferred page initialization timing, memory summary output, `mminit_loglevel` diagnostics, successful memory hotplug/onlining, ZONE_DEVICE page initialization, CMA pageblock accounting, and absence of allocator/page poisoning warnings during early boot.
