# Research: sources/linux/include/linux/cma.h

## Purpose
This header declares the Contiguous Memory Allocator interface for reserving, querying, allocating, and releasing physically contiguous memory areas.

## Important APIs/Data Structures
`struct cma` is opaque. Constants include `CMA_MAX_NAME`, `CMA_MIN_ALIGNMENT_PAGES`, and `CMA_MIN_ALIGNMENT_BYTES`. APIs include `cma_declare_contiguous_nid()`, `cma_declare_contiguous()`, `cma_declare_contiguous_multi()`, `cma_init_reserved_mem()`, `cma_alloc()`, `cma_release()`, frozen allocation helpers, `cma_for_each_area()`, `cma_intersects()`, and `cma_reserve_pages_on_error()`.

## Control Flow
Early boot code declares or initializes reserved memory areas. Drivers or subsystems allocate page ranges from a CMA area with count and alignment constraints, then release them when done. Iteration and intersection helpers inspect global CMA areas.

## Dependencies
It depends on memory-management types such as `phys_addr_t`, `struct page`, `gfp_t`, `nid`, page size, and pageblock alignment. `MAX_CMA_AREAS` depends on `CONFIG_CMA_AREAS`.

## Integration Points
CMA integrates reserved-memory setup, DMA-capable devices needing contiguous memory, and memory hotplug/error-handling paths.

## Risks
Alignment and range parameters are critical; invalid early reservation can reduce available memory or overlap reserved regions. Allocations may fail under fragmentation or unsuitable GFP flags. Frozen allocation APIs have specialized lifecycle expectations.

## Test/Build Signals
Build signals include CMA config availability and architecture pageblock definitions. Runtime signals include `totalcma_pages`, successful reserve/init messages, allocation success under target workloads, and correct release accounting.
