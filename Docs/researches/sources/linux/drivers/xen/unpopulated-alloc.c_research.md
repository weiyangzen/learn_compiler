# Research: sources/linux/drivers/xen/unpopulated-alloc.c

## Purpose
This file allocates and recycles "unpopulated" struct pages for Xen mappings that need guest physical addresses without actual RAM behind them. It is used for foreign mappings and falls back to ballooned pages when no suitable resource window exists.

## Important APIs and Data Structures
The exported APIs are `xen_alloc_unpopulated_pages()` and `xen_free_unpopulated_pages()`. `page_list` and `list_count` form a protected free list of scratch pages. `target_resource` identifies the guest physical/IOMEM resource from which scratch ranges are allocated. `xen_unpopulated_pages` records boot-time page adjustment data.

## Control Flow
Early init calls `arch_xen_unpopulated_init()` to select a target resource. Allocation falls back to ballooned pages if no target exists. Otherwise it locks the list, calls `fill_list()` when more pages are needed, removes pages from the free list, and on PV guests ensures p2m entries exist. `fill_list()` allocates an IOMEM resource aligned to memory-hotplug sections, optionally reserves it in `iomem_resource`, creates a generic `dev_pagemap`, invalidates PV p2m entries, remaps pages, and pushes them onto the free list. Freeing returns pages to the list.

## Dependencies
The file depends on Xen balloon/page helpers, p2m functions for PV MMU, memory-hotplug pluggable ranges, resource allocation, `memremap_pages()`, `dev_pagemap`, and an optional architecture override for target resource selection.

## Integration Points
`privcmd.c` uses these pages for auto-translated foreign mappings. Other Xen grant or mapping code can allocate scratch pages without consuming real guest RAM. Architectures may override `arch_xen_unpopulated_init()` to provide a Xen-specific unused address resource.

## Risks
Resource allocation and `memremap_pages()` must be section-aligned and must not collide with real devices. PV p2m invalidation is intentionally not restored on some failures, relying on the range being reserved from device use. Allocation rollback after `xen_alloc_p2m_entry()` failure must return all pages already popped. The free list is global, so lock coverage is required.

## Test and Build Signals
Build requires Xen balloon/page support, memremap, and optional PV MMU support. Runtime signals include successful early init on Xen, allocation/free cycles through `xen_alloc_unpopulated_pages()`, correct fallback to ballooned pages when no resource is available, and no resource leaks or p2m failures during repeated foreign map/unmap tests.
