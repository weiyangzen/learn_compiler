# Research: sources/linux/mm/percpu.c

## Purpose

`percpu.c` implements the generic dynamic per-CPU allocator and early per-CPU area setup. It manages per-CPU chunks, bitmap-based suballocations within each chunk, lazy population and depopulation of backing pages, reserved allocations for module/static per-CPU needs, and boot-time construction of the first per-CPU chunk for SMP and UP configurations.

## Important APIs and Data Structures

- Exported allocation/free APIs: `pcpu_alloc_noprof()`, `free_percpu()`, `pcpu_nr_pages()`, `__is_kernel_percpu_address()`, and `is_kernel_percpu_address()`.
- Boot/setup APIs: `pcpu_alloc_alloc_info()`, `pcpu_free_alloc_info()`, `pcpu_setup_first_chunk()`, `pcpu_embed_first_chunk()`, `pcpu_page_first_chunk()`, and `setup_per_cpu_areas()`.
- Global allocator state includes `pcpu_first_chunk`, `pcpu_reserved_chunk`, `pcpu_chunk_lists`, `pcpu_base_addr`, `pcpu_unit_map`, `pcpu_unit_offsets`, `pcpu_nr_units`, `pcpu_unit_size`, `pcpu_atom_size`, and `pcpu_nr_empty_pop_pages`.
- `struct pcpu_chunk` is the central chunk object. This file manipulates its `base_addr`, `alloc_map`, `bound_map`, `md_blocks`, `populated`, `free_bytes`, `nr_populated`, `nr_empty_pop_pages`, and list placement.
- `struct pcpu_block_md` stores allocator hints such as `first_free`, `left_free`, `right_free`, `contig_hint`, `contig_hint_start`, and `scan_hint`.
- `struct pcpu_alloc_info` and `struct pcpu_group_info` describe boot-time unit layout, CPU grouping, static/reserved/dynamic sizes, atom size, allocation size, and CPU-to-unit mapping.

## Control Flow

Runtime allocation starts in `pcpu_alloc_noprof()`. It normalizes size and alignment to `PCPU_MIN_ALLOC_SIZE`, validates limits, runs optional memcg hooks, then searches the reserved chunk or normal chunk slots under `pcpu_lock`. It uses `pcpu_find_block_fit()` and `pcpu_alloc_area()` to reserve bitmap space. Non-atomic allocations may create a chunk with `pcpu_create_chunk()` and populate missing pages with `pcpu_populate_chunk()` before zeroing every CPU copy and returning an address converted through `__addr_to_pcpu_ptr()`.

Freeing starts in `free_percpu()`. It converts the per-CPU pointer back to a canonical address, finds the owning chunk via `pcpu_chunk_addr_search()`, frees the bitmap range with `pcpu_free_area()`, runs allocation-tag and memcg free hooks, and schedules balancing if a chunk became fully free or reclaimable.

Chunk metadata maintenance is split across hint helpers. Allocation updates `alloc_map`, `bound_map`, free byte counts, block hints, empty-page counters, and chunk list slot placement. Freeing reverses the bitmap state, refreshes hints with `pcpu_block_update_hint_free()`, and may isolate chunks for depopulation.

Background balancing runs from `pcpu_balance_workfn()`. It holds `pcpu_alloc_mutex` and uses `pcpu_balance_free()`, `pcpu_reclaim_populated()`, and `pcpu_balance_populated()` to keep a small reserve of populated free pages for atomic allocations while destroying surplus empty chunks and depopulating idle pages.

Boot setup builds or consumes a `pcpu_alloc_info`, initializes first/reserved chunks in `pcpu_setup_first_chunk()`, and establishes `pcpu_base_addr`, unit maps, group metadata, slots, and populated-page counters. SMP paths support embedded first chunks and page-remapped first chunks; UP setup creates one dynamic unit with identity-style per-CPU addressing.

## Dependencies

The file depends on bitmap helpers, CPU masks, memblock, vmalloc, slab, workqueues, memcg, kmemleak, GFP context handling, tracing from `trace/events/percpu.h`, architecture cache/TLB hooks, and implementation fragments from either `percpu-km.c` or `percpu-vm.c`. Boot-time paths depend on `__per_cpu_start`, `__per_cpu_end`, `PERCPU_MODULE_RESERVE`, `PERCPU_DYNAMIC_RESERVE`, and architecture-provided optional setup hooks.

## Integration Points

Allocator users call the exported per-CPU allocation APIs indirectly through higher-level per-CPU allocation wrappers. Architecture setup integrates through `pcpu_embed_first_chunk()`, `pcpu_page_first_chunk()`, `pcpu_populate_pte()`, or a custom `setup_per_cpu_areas()`. Memcg and allocation profiling integrate via the pre/post allocation hooks and per-object extension storage. Tracepoints record allocation, free, and chunk creation events. Memory reporting uses `pcpu_nr_pages()`.

## Risks

This code is concurrency-sensitive: `pcpu_lock` protects allocator state while `pcpu_alloc_mutex` serializes chunk creation, destruction, page population, and depopulation. Incorrect lock ordering can deadlock with reclaim or allocator users. Bitmap and hint corruption can make allocations overlap, leak, or become undiscoverable. Atomic allocations depend on the populated-page reserve; failures schedule balancing but large atomic allocations remain explicitly unreliable. Boot setup performs hard `BUG()` checks because invalid CPU grouping or size alignment would poison all later per-CPU addressing. Address conversion logic is architecture-sensitive, especially on SMP.

## Test and Build Signals

Build coverage depends heavily on configuration: `CONFIG_SMP`, `CONFIG_NEED_PER_CPU_KM`, `CONFIG_NEED_PER_CPU_EMBED_FIRST_CHUNK`, `CONFIG_NEED_PER_CPU_PAGE_FIRST_CHUNK`, `CONFIG_NUMA`, `CONFIG_MEMCG`, and allocation profiling all change compiled paths. Runtime signals include `pr_warn()` allocation failures, boot `pcpu-alloc` layout dumps, tracepoints, kmemleak per-CPU tracking, and `pcpu_nr_pages()` memory accounting. Robust testing should exercise early boot setup, dynamic allocation/free, reserved allocations, atomic allocation pressure, chunk reclaim, and both first-chunk construction modes where available.
