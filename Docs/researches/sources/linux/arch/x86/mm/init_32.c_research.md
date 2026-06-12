# Research: sources/linux/arch/x86/mm/init_32.c

## Purpose
Implements 32-bit x86 page-table construction and memory initialization details: lowmem/highmem partitioning, direct-map page table creation, fixmap/pkmap setup, early ioremap page-table allocation, and final read-only/NX protections for the kernel image.

## Important APIs/data structures
- Page-table builders: `one_md_table_init()`, `one_page_table_init()`, `populate_extra_pmd()`, `populate_extra_pte()`, `page_table_range_init()`.
- Direct-map creator: `kernel_physical_mapping_init()`, with two-pass attribute setup for PSE and PTE mappings.
- Early/fixmap helpers: `sync_initial_page_table()`, `native_pagetable_init()`, `early_ioremap_page_table_range_init()`.
- Memory sizing/init: `find_low_pfn_range()`, `initmem_init()`, `paging_init()`, `mem_init()`.
- Protection/cleanup: `test_wp_bit()`, `mark_rodata_ro()`, `mark_nxdata_nx()`.
- State: `highstart_pfn`, `highend_pfn`, `highmem_pages`, `__vmalloc_start_set`, exported PTE masks.

## Control flow
Early setup allocates PMD/PTE tables on demand with contiguous low-memory pages. `kernel_physical_mapping_init()` builds the direct map from `PAGE_OFFSET`, performing two iterations: the first preserves early-boot identity-map attributes while establishing page size, and the second applies final executable/global/NX attributes without violating Intel TLB update rules.

`find_low_pfn_range()` decides whether RAM fits in lowmem or must be split into highmem, honoring the `highmem=` boot parameter. `initmem_init()` then computes `high_memory`, marks vmalloc start as ready, and logs mapped versus available low memory.

Later boot paths initialize permanent kmaps/fixmaps, flush TLBs, validate supervisor WP behavior with a temporary RO fixmap, and finally lock down kernel text/rodata through `mark_rodata_ro()` plus NX on the data tail.

## Dependencies
- Shared helpers from `init.c` through `mm_internal.h`, especially `alloc_low_pages()` and global page-size policy.
- x86-32 paging variants including PAE/non-PAE, highmem, fixmap, pkmap, OLPC devicetree setup.
- memblock/e820 and global boot variables such as `max_pfn`, `max_low_pfn`, `swapper_pg_dir`.

## Integration points
- Supplies the 32-bit implementation of `kernel_physical_mapping_init()` used by shared init logic.
- Exposes `populate_extra_pmd/pte()` and early-ioremap page-table setup used by fixmap and other early mappings.
- Coordinates with debug-pagealloc, initmem freeing, and read-only/NX enforcement from the shared layer.

## Risks
- The two-pass direct-map update exists to respect hardware TLB rules; simplifying it would risk subtle stale-translation bugs.
- Highmem boundary logic affects all later lowmem assumptions, including vmalloc/fixmap layout.
- `native_pagetable_init()` assumes no large page remains past `max_low_pfn`; if boot mappings violate that invariant it deliberately `BUG()`s.

## Test/build signals
- Sensitive to `CONFIG_X86_PAE`, `CONFIG_HIGHMEM`, and `CONFIG_DEBUG_PAGEALLOC`.
- Boot logs expose highmem/lowmem sizing, mapped RAM ranges, and WP/NX status.
- Good validation includes 32-bit boots with and without PAE/highmem, fixmap-heavy early boot, and read-only text enforcement checks.
