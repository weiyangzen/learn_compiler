# Research: sources/linux/arch/s390/mm/vmem.c

## Purpose
Manages s390 kernel virtual memory mapping infrastructure for the direct map and `vmemmap`, including hierarchical table creation/removal, large-page use, hotplug-safe population, and individual 4K map/unmap helpers.

## Important APIs/Data Structures
- Allocation helpers: `vmem_crst_alloc()`, `vmem_pte_alloc()`, internal `vmem_alloc_pages()` / `vmem_free_pages()`.
- Mapping APIs: `vmem_add_mapping()`, `vmem_remove_mapping()`, `vmemmap_populate()`, `vmemmap_free()`, `vmem_map_4k_page()`, `vmem_unmap_4k_page()`, `vmem_get_alloc_pte()`.
- Range/table walkers: `modify_pagetable()` descending through `modify_p4d_table()`, `modify_pud_table()`, `modify_pmd_table()`, `modify_pte_table()`.
- `unused_sub_pmd_start` plus `PAGE_UNUSED` encode vmemmap sub-PMD reuse state.
- Global `vmem_mutex` serializes mapping mutations.

## Control Flow
High-level add/remove entry points validate the requested physical range against `arch_get_mappable_range()` and then call `modify_pagetable()` under `vmem_mutex`. The walker allocates or tears down upper-level tables on demand, preferring large 2G PUD or 1M PMD direct-map leaves when facilities and alignment allow. `vmemmap_populate()` uses the same machinery in non-direct mode, optionally backed by `vmem_altmap`, and tracks partially used PMD-sized memmap pages so unused portions can be marked with `PAGE_UNUSED` and later reclaimed. `vmem_map_init()` finalizes initial kernel text/rodata permissions and special executable lowcore behavior.

## Dependencies
- Memory hotplug, memblock, altmap, debug-pagealloc, TLB flush, and s390 page-attribute helpers.
- Facility checks `cpu_has_edat1()` / `cpu_has_edat2()` govern large direct-map leaf usage.
- Direct-map accounting through `update_page_count()`.

## Integration Points
- Backbone for memory hotplug direct-map extension/removal and for vmemmap population.
- Used by external-memory/DCSS code to map newly added physical ranges.
- Cooperates with page-attribute code when large pages must be split for finer-grained permission changes.

## Risks
- Rollback on partial add failures is essential; incorrect unwind logic would leave mismatched tables or leaked backing pages.
- Large-page direct-map optimization interacts with debug-pagealloc and attribute-splitting logic, making edge cases subtle.
- The code explicitly refuses to operate outside the 1:1 map, vmemmap, and KASAN shadow windows; callers depend on those guardrails.

## Test/Build Signals
- `CONFIG_MEMORY_HOTPLUG` and `CONFIG_KASAN` materially alter allowed ranges and free paths.
- `vmem_map_init()` emits a boot log for write-protected kernel read-only data.
- Direct-map size counters and hotplug behavior provide the main runtime validation.
