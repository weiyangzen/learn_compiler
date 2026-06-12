# Research: sources/linux/arch/x86/mm/init_64.c

## Purpose
Implements 64-bit x86 page-table and memory initialization: dynamic construction and synchronization of kernel mappings across process PGDs, direct-map population and splitting, extra mappings, KASLR-aware cleanup, vmemmap population/removal, memory hotplug add/remove helpers, and final kernel read-only/NX protections.

## Important APIs/data structures
- Synchronization helpers: `sync_global_pgds_l5()`, `sync_global_pgds_l4()`, `arch_sync_kernel_mappings()`.
- Page-table population helpers: `fill_p4d/pud/pmd/pte()`, `set_pte_vaddr*()`, `populate_extra_pmd()`, `populate_extra_pte()`, `init_extra_mapping_wb()`, `init_extra_mapping_uc()`.
- Direct-map engine: `phys_pte_init()`, `phys_pmd_init()`, `phys_pud_init()`, `phys_p4d_init()`, `__kernel_physical_mapping_init()`, `kernel_physical_mapping_init()`, `kernel_physical_mapping_change()`.
- Cleanup/hotplug: `cleanup_highmap()`, `arch_add_memory()`, `arch_remove_memory()`, `vmemmap_populate()`, `vmemmap_free()`, pagetable removal walkers.
- Boot/runtime setup: `initmem_init()`, `paging_init()`, `mem_init()`, `preallocate_vmalloc_pages()`, `memory_block_size_bytes()`, `mark_rodata_ro()`.

## Control flow
This file starts by providing safe-or-unsafe populate/set wrappers so boot code can choose between `*_safe` and normal page-table writes. `arch_sync_kernel_mappings()` keeps kernel top-level mappings visible in all process page tables; the exact synchronization level differs between 4-level and 5-level paging.

Direct-map creation descends from PGD to PTE with large-page reuse when allowed. Existing leaf mappings are reused when page-size policy permits; otherwise they are split while preserving frame/protection attributes to satisfy Intel TLB-update constraints. New top-level PGDs trigger `sync_global_pgds()` so non-init tasks see the mapping. `kernel_physical_mapping_change()` repeats the walk using non-safe setters and relies on the caller to flush TLBs.

For memory hotplug, `arch_add_memory()` first extends the direct map, then calls generic `__add_pages()`. Removal walks page tables bottom-up, freeing hugepage tables or lower-level tables when entire ranges become unused; the vmemmap path tracks partially unused PMD-sized memmap backing with `PAGE_UNUSED` markers to allow later reclamation.

## Dependencies
- Includes `ident_map.c` directly for temporary identity-map helpers.
- Relies on shared `init.c` policy, memblock, generic hotplug code, sparsemem/vmemmap, KASLR globals, NUMA, kcore, and page-table allocators.
- Uses `pgd_lock/pgd_list` declared in `fault.c` for cross-mm kernel mapping synchronization.

## Integration points
- Supplies the 64-bit implementations consumed by shared boot code in `init.c`.
- Services many later subsystems: fixmap/ioremap extra mappings, vmalloc preallocation, memory hotplug, vmemmap sparsemem population, `/proc/kcore`, and read-only kernel hardening.
- Exposes synchronization hooks required whenever kernel mappings are added after `init` task cloning.

## Risks
- This file mixes boot-only and hotplug-time page-table manipulation, so invariants around `after_bootmem`, locking, and TLB flushing are easy to violate.
- 4-level versus 5-level paging changes not just structure depth but also which levels must be synchronized and freed.
- Memory-hotremove teardown must avoid tearing down shared identity/direct-map pieces below 1GiB and must distinguish direct-map from vmemmap ownership correctly.

## Test/build signals
- Highly sensitive to `CONFIG_MEMORY_HOTPLUG`, `CONFIG_NUMA`, `CONFIG_X86_5LEVEL`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_HUGETLB_PAGE_OPTIMIZE_VMEMMAP`.
- Boot logs show memory block size and read-only/NX setup; hotplug paths surface issues through warnings, failed memory-add/remove operations, or vmemmap verification failures.
- Useful validation includes 4-level and 5-level boots, memory hot-add/hot-remove cycles, vmalloc-heavy workloads, and sparsemem/vmemmap stress.
