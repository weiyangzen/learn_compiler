# Research: sources/linux/mm/percpu-km.c

## Purpose
`percpu-km.c` provides the contiguous kernel-memory percpu chunk backend for nommu-style architectures. Unlike the default vmalloc backend, each chunk is allocated as one contiguous `alloc_pages()` area.

## Important APIs and Data Structures
- `pcpu_create_chunk()` allocates a `pcpu_chunk`, then allocates contiguous pages for the single percpu group.
- `pcpu_destroy_chunk()` frees the contiguous page allocation and chunk metadata.
- `pcpu_addr_to_page()` resolves percpu addresses with `virt_to_page()`.
- `pcpu_verify_alloc_info()` enforces the backend's single-group restriction and warns about wasted pages.
- Population, depopulation, and TLB flush helpers are no-ops because the chunk is permanently backed by contiguous memory.

## Control Flow
Chunk creation computes the number of pages from `pcpu_group_sizes[0]`, allocates chunk metadata, allocates a power-of-two page block, tags each page with the chunk for reverse lookup, sets `data` and `base_addr`, marks the whole chunk populated under `pcpu_lock`, updates stats, and emits a trace event. Destruction reverses stats/tracing and frees the contiguous page block.

## Dependencies
The backend depends on percpu core globals, buddy page allocation, `order_base_2()`, page-address translation, `pcpu_set_page_chunk()`, population bookkeeping, stats, and tracepoints.

## Integration Points
Architectures select this backend with `CONFIG_NEED_PER_CPU_KM`; it is incompatible with `CONFIG_NEED_PER_CPU_PAGE_FIRST_CHUNK`. The common percpu allocator calls the static backend hooks by including this implementation in the percpu build.

## Risks
NUMA is unsupported and allocation info must describe exactly one group. Chunk size rounded to a power-of-two allocation can waste pages. Because chunks are contiguous and always populated, reclaim is disabled via `pcpu_should_reclaim_chunk() == false`.

## Test/Build Signals
Build signals include the compile-time error if SMP is combined with paged first chunks for this backend, and successful architecture configuration with `CONFIG_NEED_PER_CPU_KM`. Runtime signals include `pr_crit` for multiple groups, `pr_warn` for wasted pages, and percpu create/destroy tracepoints.
