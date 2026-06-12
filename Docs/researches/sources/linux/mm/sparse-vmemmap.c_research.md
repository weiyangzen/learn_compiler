# Research: sources/linux/mm/sparse-vmemmap.c

## Purpose

`sparse-vmemmap.c` implements the VMEMMAP backing for sparse memory sections. It allocates page-table pages and backing pages for `struct page` arrays, populates the kernel page tables that make `pfn_to_page()` and `page_to_pfn()` simple address calculations, supports alternate memmap allocations for device memory, and handles memory-hotplug activation/deactivation for sparse subsections.

## Important APIs/Data Structures

- Allocation helpers: `vmemmap_alloc_block()`, `vmemmap_alloc_block_buf()`, `altmap_alloc_block_buf()`, and the boot-only `__earlyonly_bootmem_alloc()` choose slab/page allocator, memblock, sparse preallocation buffer, or `struct vmem_altmap`.
- Page-table population helpers: `vmemmap_pgd_populate()`, `vmemmap_p4d_populate()`, `vmemmap_pud_populate()`, `vmemmap_pmd_populate()`, `vmemmap_pte_populate()`, and `vmemmap_populate_basepages()`.
- Huge/optimized population paths: `vmemmap_populate_hugepages()`, weak `vmemmap_set_pmd()` and `vmemmap_check_pmd()`, optional `vmemmap_populate_hvo()`, and default `vmemmap_populate_compound_pages()`.
- Section APIs: `__populate_section_memmap()`, `sparse_init_subsection_map()`, `sparse_add_section()`, and `sparse_remove_section()`.
- Hotplug state helpers: `online_mem_sections()`, `offline_mem_sections()`, `section_activate()`, `section_deactivate()`, `fill_subsection_map()`, and `clear_subsection_map()`.
- Key data structures are `struct mem_section`, `struct mem_section_usage`, subsection bitmaps, `struct vmem_altmap`, `struct dev_pagemap`, and zone `vmemmap_tails[]` for hugetlb optimized tail page reuse.

## Control Flow

The normal base-page path starts with `__populate_section_memmap()`, converts the PFN range into the corresponding vmemmap virtual range, validates subsection alignment, and delegates to `vmemmap_populate()` or `vmemmap_populate_compound_pages()` when `vmemmap_can_optimize()` allows device-memory compound-page deduplication. `vmemmap_populate_basepages()` walks page-sized chunks; each chunk calls `vmemmap_populate_address()`, which builds the full PGD-to-PTE path and installs a PTE mapping either newly allocated backing memory or a supplied PFN.

`vmemmap_populate_hugepages()` walks PMD-sized spans. It tries to allocate one PMD-sized backing block and lets architecture hooks install/check huge vmemmap PMDs. If huge allocation fails without an altmap, it falls back to base pages; with an altmap, failure is treated as a configuration error.

The compound-page optimization path maps head and first-tail `struct page` storage normally, then reuses the same tail backing page across the rest of the compound vmemmap range. `VMEMMAP_POPULATE_PAGEREF` increments the backing page reference when an existing page-table PFN is reused, pairing with later freeing from init-mm page tables.

Hot-add calls `sparse_add_section()`: initialize the sparse index, activate subsection bits and allocate `mem_section_usage` if needed, populate vmemmap backing unless an early partial section can be reused, poison newly available `struct page` objects, mark the section present, and call `sparse_init_one_section()`. Hot-remove calls `sparse_remove_section()`, which clears subsection bits; if the section becomes empty, it clears `SECTION_HAS_MEM_MAP`, frees or preserves `ms->usage` depending on early/boot allocation, releases vmemmap backing, and finally nulls `section_mem_map`.

## Dependencies

This file depends on sparsemem/VMEMMAP definitions from MM zone headers, memblock boot allocation, slab/page allocation availability, architecture page-table population primitives, TLB/PTE helpers, `hugetlb_vmemmap.h`, and internal sparse helpers from `internal.h`. Optional paths are controlled by `CONFIG_SPARSEMEM_VMEMMAP_PREINIT`, `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP`, and `CONFIG_MEMORY_HOTPLUG`.

## Integration Points

`sparse.c` calls `__populate_section_memmap()` during early sparse initialization. Memory hotplug uses `sparse_add_section()` and `sparse_remove_section()` to make PFN ranges valid or invalid. Device memory and `memremap_pages()` feed `struct dev_pagemap` and `struct vmem_altmap` into the population path. Hugetlb optimized vmemmap initialization uses the preinit hooks and write-protection helper `vmemmap_wrprotect_hvo()`. Architecture code can override huge PMD setup/check behavior through weak hooks.

## Risks

- Vmemmap population requires strict PFN and size alignment to `PAGES_PER_SUBSECTION`; misaligned inputs are rejected with warnings.
- Altmap allocation has no fallback in the huge-PMD path; incorrect altmap size or alignment can fail memory onlining.
- Reusing vmemmap backing for compound tails relies on page-table ordering and reference-count pairing; missing `VMEMMAP_POPULATE_PAGEREF` handling can cause use-after-free or leaks.
- Section deactivation is subtle for early sections because boot-allocated usage maps may share pages and cannot always be freed.
- Subsection bitmap corruption would make `pfn_valid()` and section lifecycle disagree with mapped vmemmap backing.
- Huge PMD hooks are architecture-sensitive and must match TLB/cache/PTE semantics.

## Test/Build Signals

Useful build coverage includes `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP`, device-memory hotplug, and architecture huge-vmemmap PMD support. Runtime signals include successful boot sparse initialization, memory hot-add/hot-remove at full-section and subsection granularity, no off-node warnings from `vmemmap_verify()` except expected NUMA layouts, no leaks in memmap page counters, successful altmap-backed devmap onlining, and no warnings from duplicate subsection activation/deactivation.
