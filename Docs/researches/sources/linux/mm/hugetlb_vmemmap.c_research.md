# Research: sources/linux/mm/hugetlb_vmemmap.c

## Purpose
`hugetlb_vmemmap.c` implements HugeTLB Vmemmap Optimization (HVO): it deduplicates the `struct page` backing memory for HugeTLB folios so most tail-page vmemmap entries map to shared read-only metadata pages, then restores those vmemmap pages when a HugeTLB folio must return to the buddy allocator. It also handles boot-time pre-HVO for sparse vmemmap preinitialization and exposes runtime enablement through the `hugetlb_free_vmemmap` early parameter and a `vm.hugetlb_optimize_vmemmap` sysctl.

## Important APIs and Data Structures
The core internal state is `struct vmemmap_remap_walk`, which carries a PTE callback, walked PTE count, head/tail vmemmap pages, a temporary page list, and remap flags. Public entry points are `hugetlb_vmemmap_restore_folio()`, `hugetlb_vmemmap_restore_folios()`, `hugetlb_vmemmap_optimize_folio()`, `hugetlb_vmemmap_optimize_folios()`, and `hugetlb_vmemmap_optimize_bootmem_folios()`. With `CONFIG_SPARSEMEM_VMEMMAP_PREINIT`, `hugetlb_vmemmap_init_early()` and `hugetlb_vmemmap_init_late()` provide bootmem preinitialization. The remap helpers include `vmemmap_remap_range()`, `vmemmap_remap_split()`, `vmemmap_remap_free()`, `vmemmap_remap_alloc()`, `vmemmap_remap_pte()`, and `vmemmap_restore_pte()`.

## Control Flow
Optimization first checks `vmemmap_should_optimize_folio()`, obtains or allocates a per-zone shared tail page via `vmemmap_get_tail()`, copies the folio head metadata into a fresh vmemmap head page, and walks the vmemmap page tables to replace mappings. `vmemmap_pmd_entry()` splits leaf PMDs when needed, while `vmemmap_pte_entry()` calls the active remap callback. Remapped old vmemmap pages are accumulated and freed after required TLB flushing. Restoration allocates replacement vmemmap pages, walks the optimized range after `HUGETLB_VMEMMAP_RESERVE_SIZE`, initializes restored tail metadata from existing compound tail metadata, and clears the optimized folio flag. Batched optimize/restore paths defer TLB flushes with `VMEMMAP_REMAP_NO_TLB_FLUSH` and finish with `flush_tlb_all()`.

## Dependencies
This file depends on the interface in `hugetlb_vmemmap.h` for size calculations and exported prototypes, and on `internal.h` for compound-tail initialization and memory-management helpers. It uses kernel page-table walking, `init_mm.page_table_lock`, TLB flush primitives, memblock/bootmem accounting, `hstate` HugeTLB geometry, sparsemem section helpers, and per-zone `vmemmap_tails`.

## Integration Points
HugeTLB code calls the optimize and restore entry points while allocating, freeing, dissolving, or boot-initializing HugeTLB folios. Sparsemem and memory-hotplug paths interact through vmemmap population, section marking, `PageVmemmapSelfHosted()` checks, and bootmem accounting. The sysctl registration occurs in `hugetlb_vmemmap_init()` only when at least one hstate is optimizable.

## Risks
The highest risk is page-table correctness: missing barriers, wrong TLB flush ordering, or failed rollback after a partial remap can expose stale `struct page` metadata. Memory-hotplug self-hosted vmemmap pages are rejected because freeing their backing pages would corrupt the metadata that describes them. Batched no-flush mode requires the optimized flag to be set before remapping so old and new head metadata stay coherent. Boot pre-HVO has strict alignment and zone-span requirements; invalid zone layout forces fallback to normal vmemmap population.

## Test and Build Signals
Build coverage depends on `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP`, with extra paths under `CONFIG_SPARSEMEM_VMEMMAP_PREINIT` and memory-hotplug conditionals. Compile-time checks include `BUILD_BUG_ON(__NR_USED_SUBPAGE > HUGETLB_VMEMMAP_RESERVE_PAGES)`. Runtime signals include `pr_fmt("HugeTLB: ...")`, `VM_WARN_ON_ONCE_FOLIO()` assertions, sysctl visibility, and correct HugeTLB allocation/free behavior under HVO-enabled and disabled boot parameters.
