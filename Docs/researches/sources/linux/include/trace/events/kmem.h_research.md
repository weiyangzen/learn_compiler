# Research: sources/linux/include/trace/events/kmem.h

## Purpose
`kmem.h` defines memory allocation tracepoints for slab/kmalloc/kfree, page allocation/free, extfrag, watermark setup, reserve calculation, RSS stats, and zone-locked allocation.

## Important APIs/data structures
- `TRACE_SYSTEM` is `kmem`.
- Trace events: `kmem_cache_alloc`, `kmalloc`, `kfree`, `kmem_cache_free`, `mm_page_free`, `mm_page_free_batched`, `mm_page_alloc`, `mm_page_pcpu_drain`, `mm_page_alloc_extfrag`, `mm_setup_per_zone_wmarks`, `mm_setup_per_zone_lowmem_reserve`, `mm_calculate_totalreserve_pages`, `rss_stat`, `mm_page_alloc_zone_locked`
- Event classes/templates: `mm_page`
- Events capture call sites, pointers, cache names, requested/allocated bytes, GFP flags via `mmflags.h`, node, order, migratetype, page PFN, zone names, and RSS counters.

## Control flow
Allocator paths emit allocation/free events at slab and page granularity, plus setup/stat events when VM watermarks, reserves, or RSS accounting change.

## Dependencies
- Direct includes: `linux/types.h`, `linux/tracepoint.h`, `trace/events/mmflags.h`, `trace/define_trace.h`
- Includes `linux/types.h`, `linux/tracepoint.h`, and `trace/events/mmflags.h` for flag decoding.

## Integration points
Core tracing interface for allocator latency, leak investigation, fragmentation analysis, and memory accounting.

## Risks
Allocation tracing is extremely high-volume and can affect timing; pointer/PFN fields are sensitive and may be restricted by kernel pointer formatting.

## Test/build signals
Build validates MM allocator tracepoint call sites; runtime signal is `events/kmem/*` during allocations and memory-management setup.
