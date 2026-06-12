# Research: sources/linux/mm/percpu-vm.c

## Purpose
`percpu-vm.c` is the default vmalloc-area percpu chunk backend. It reserves vmalloc virtual areas for chunks and populates/depopulates physical pages per CPU and page range on demand.

## Important APIs and Data Structures
- `pcpu_create_chunk()` reserves vmalloc areas for percpu groups and initializes chunk base addressing.
- `pcpu_populate_chunk()` allocates pages, maps them into each CPU unit, and flushes caches.
- `pcpu_depopulate_chunk()` unmaps pages, records backing pages, and frees them.
- `pcpu_map_pages()` and `pcpu_unmap_pages()` perform per-CPU virtual mappings.
- `pcpu_should_reclaim_chunk()` decides whether a chunk should move to depopulation/reclaim lists.

## Control Flow
Population obtains a shared temporary page array protected by `pcpu_alloc_mutex`, allocates one page per CPU per requested page index, maps pages into the chunk's vmalloc addresses, sets page-to-chunk reverse lookup, and flushes vmap caches. Mapping failures unmap already-mapped CPUs and flush TLBs. Depopulation flushes caches before unmap, records current pages via `vmalloc_to_page()`, unmaps ranges for all CPUs, then frees pages; callers perform the required post-unmap TLB flush when needed. Chunk creation reserves vmalloc areas; destruction frees them.

## Dependencies
This backend depends on vmalloc/vmap APIs, per-CPU group offsets/sizes, NUMA-aware page allocation through `cpu_to_node()`, cache and TLB flush helpers, `pcpu_alloc_mutex`, `pcpu_lock`, stats, and tracepoints.

## Integration Points
The common percpu allocator calls these backend hooks to grow, shrink, reclaim, and resolve dynamic percpu chunks. Reverse lookup is maintained with `pcpu_set_page_chunk()` and `pcpu_addr_to_page()`. Reclaim integrates with global empty-populated-page accounting and the sidelined/to-depopulate chunk slots described in `percpu-internal.h`.

## Risks
The temporary pages array is singleton state and must be serialized by `pcpu_alloc_mutex`. Immutable pre-mapped chunks must not use `pcpu_chunk_page()`. Correct cache/TLB flushing around vmap/vunmap is architecture-sensitive. Reclaim must not target first or reserved chunks, and bad empty-page accounting could cause premature depopulation or missed reclaim.

## Test/Build Signals
Build signals include the default percpu allocator configuration and vmalloc support. Runtime signals include percpu create/destroy tracepoints, WARNs for immutable chunk page lookup or missing pages during unmap, allocation failures returning `-ENOMEM`, and reclaim movement of chunks with many empty populated pages.
