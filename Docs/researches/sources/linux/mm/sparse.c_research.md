# Research: sources/linux/mm/sparse.c

## Purpose

`sparse.c` implements generic sparse-memory section discovery and early initialization. It records which physical memory sections exist, allocates or indexes `struct mem_section` arrays, allocates per-section usage metadata, creates each section's `struct page` memmap backing, and initializes sparse sections before normal page initialization.

## Important APIs/Data Structures

- Global section state: `mem_section`, exported for sparsemem users, and `__highest_present_section_nr`.
- Optional node lookup state: `section_to_node_table[]`, `memdesc_nid()`, and `set_section_nid()` when node IDs are not stored directly in page flags.
- Sparse index helpers: `sparse_index_alloc()` and `sparse_index_init()` allocate section-root arrays under `CONFIG_SPARSEMEM_EXTREME`.
- Early node encoding helpers: `sparse_encode_early_nid()` and `sparse_early_nid()` temporarily store NUMA node IDs in `section_mem_map`.
- Presence/setup functions: `memory_present()`, `memblocks_present()`, `sparse_init()`, and `sparse_init_nid()`.
- Memmap allocation helpers: `section_map_size()`, fallback `__populate_section_memmap()` for non-VMEMMAP sparsemem, `sparse_buffer_init()`, `sparse_buffer_alloc()`, and `sparse_buffer_fini()`.
- Usage metadata helpers: `mem_section_usage_size()`, `sparse_usage_init()`, `sparse_init_early_section()`, and `sparse_usage_fini()`.

## Control Flow

`sparse_init()` begins by validating `struct mem_section` layout assumptions and calling `memblocks_present()`. `memblocks_present()` allocates the root section pointer array when sparsemem-extreme is enabled, then iterates all memblock PFN ranges and calls `memory_present()` for each range. `memory_present()` section-aligns the start, clamps the range to sparsemem model limits, initializes section indexes, records the node, marks previously empty sections present, and stores the early node ID in `section_mem_map`.

After all ranges are marked present, `sparse_init()` groups adjacent present sections by encoded node ID. For each node span, `sparse_init_nid()` allocates a contiguous buffer for `struct mem_section_usage`, preallocates a sparse memmap buffer sized for all sections on the node, runs optional vmemmap preinit hooks, and iterates present section numbers. Sections that were not preinitialized call `__populate_section_memmap()` for `PAGES_PER_SECTION`, account boot memmap pages, and call `sparse_init_early_section()` to install the memmap pointer and section usage metadata.

If allocation fails partway through a node, `sparse_init_nid()` clears the remaining uninitialized present sections so later code will not treat unavailable memory as valid. At the end of sparse initialization, `vmemmap_populate_print_last()` gives architecture VMEMMAP code a final reporting hook.

For non-VMEMMAP sparsemem, this file provides `__populate_section_memmap()` by first trying the sparse preallocation buffer and then falling back to `memmap_alloc()` with section-size alignment. Under VMEMMAP, `sparse-vmemmap.c` supplies the actual implementation.

## Dependencies

The file depends on memblock PFN-range enumeration, sparsemem section macros from MM zone headers, bootmem/memmap allocation, highmem and swap-related type definitions, bootmem accounting, and vmstat pageblock setup. VMEMMAP-specific hooks are weak or supplied externally. Compile-time behavior changes with `CONFIG_SPARSEMEM_EXTREME`, `CONFIG_SPARSEMEM_VMEMMAP`, `NODE_NOT_IN_PAGE_FLAGS`, and architecture physical address limits.

## Integration Points

This is the early sparsemem coordinator used before normal page allocator operation. It feeds `__populate_section_memmap()` in `sparse-vmemmap.c` or the local non-VMEMMAP allocator, calls `sparse_init_one_section()` from shared sparse helpers, and prepares section metadata consumed by `pfn_valid()`, `pfn_to_page()`, memory hotplug, NUMA node lookup, pageblock setup, and later memmap initialization.

## Risks

- The early node ID is temporarily encoded in `section_mem_map`; any reader assuming it already contains a real memmap pointer would misinterpret state.
- Physical range clamping in `mminit_validate_memmodel_limits()` protects sparsemem addressability; architecture limit mismatches can silently discard memory after warning.
- `sparse_init_nid()` failure handling deliberately clears later present sections, reducing available memory to avoid invalid `struct page` references.
- The sparse preallocation buffer frees alignment padding as it advances; incorrect sizing or missing `sparse_buffer_fini()` would waste or leak boot memory.
- `CONFIG_SPARSEMEM_EXTREME` relies on hotplug serialization for races around sparse index allocation.

## Test/Build Signals

Build signals include successful configurations with and without `CONFIG_SPARSEMEM_EXTREME`, with and without `CONFIG_SPARSEMEM_VMEMMAP`, and systems where `NODE_NOT_IN_PAGE_FLAGS` is enabled. Runtime signals include early boot logs without memmodel-limit warnings, expected NUMA section grouping, no "usemap allocation failed" or "memory map backing failed" errors, correct `pfn_valid()` behavior over sparse holes, and stable memory hotplug operation on top of the initialized section tables.
