# Research: sources/linux/include/linux/gfp.h

## Purpose
This header exposes page and folio allocation helpers built around GFP flags. It converts allocation context into migratetypes, zones, zonelists, reclaim behavior, and concrete page allocator entry points.

## Important APIs/Data Structures
Helpers include `default_gfp()`, `gfp_migratetype()`, `gfpflags_allow_blocking()`, `gfpflags_allow_spinning()`, `gfp_zone()`, `gfp_zonelist()`, `gfp_nested_mask()`, `node_zonelist()`, and architecture hooks `arch_alloc_page()`/`arch_free_page()`. Allocation APIs include `__alloc_pages()`, `__folio_alloc()`, bulk allocation, node-specific allocation, `alloc_pages()`, `folio_alloc()`, `alloc_page()`, `alloc_pages_nolock()`, `__get_free_pages()`, `get_zeroed_page()`, exact-size page allocation, and free helpers. Contiguous allocation APIs appear under `CONFIG_CONTIG_ALLOC`.

## Control Flow
Callers supply GFP flags and an order. Inline helpers derive migratetype, target zone, fallback zonelist, and nested-allocation masks before invoking allocator implementations. NUMA builds dispatch through policy-aware functions; non-NUMA builds inline to local node allocation.

## Dependencies
The header depends on `gfp_types.h`, mmzone, topology, allocation hooks/tags, cleanup helpers, scheduler state, NUMA policy types, zones, pages, folios, and optional contiguous allocation support.

## Integration Points
It is the central include for page allocation across the kernel. Slab, VFS, networking, drivers, THP, CMA, and internal allocation tracking all depend on its APIs and flag semantics.

## Risks
Invalid zone flag combinations trigger VM bugs. `__GFP_THISNODE`, reclaim flags, and nested masks can change allocation failure and deadlock behavior. Callers must check allocation failures except for carefully justified `__GFP_NOFAIL` paths.

## Test/Build Signals
Build NUMA/non-NUMA, highmem, DMA/DMA32, compaction, and contiguous allocation configurations. Runtime signals include zone selection assertions, reclaim behavior, allocation failure handling, bulk allocation counts, exact-size free correctness, and CMA/contiguous range tests.
