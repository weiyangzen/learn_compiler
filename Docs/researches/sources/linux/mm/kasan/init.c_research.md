# Research: sources/linux/mm/kasan/init.c

## Purpose
`init.c` initializes and maintains KASAN shadow page tables for software-shadow KASAN modes. It maps large shadow ranges to a shared read-only early shadow page, and can later add or remove zero-shadow mappings for memory ranges such as vmalloc or vmemmap.

## Important APIs and Data Structures
The file defines `kasan_early_shadow_page` plus early page-table arrays for configured levels: `kasan_early_shadow_p4d`, `kasan_early_shadow_pud`, `kasan_early_shadow_pmd`, and `kasan_early_shadow_pte`. Public functions are `kasan_populate_early_shadow()`, `kasan_remove_zero_shadow()`, and `kasan_add_zero_shadow()`. Internal helpers populate or free page-table levels and detect whether entries point at early shadow tables.

## Control Flow
`kasan_populate_early_shadow()` walks the kernel page table from a shadow start to end address. For aligned large ranges it installs shared early shadow tables; for partial ranges it allocates lower-level tables either via slab-backed page-table allocators or `memblock_alloc_try_nid()` before slab is available. Removal walks the corresponding shadow range, clears entries that map the shared early shadow page, and frees empty page-table levels. Adding zero shadow repopulates the early shadow mapping and rolls back on failure.

## Dependencies
The file depends on memblock allocation, kernel page-table primitives, `init_mm`, `lm_alias()`, `__pa_symbol()`, KASAN address translation, and the configured number of page-table levels. It includes `kasan.h` for granule and shadow constants.

## Integration Points
Architecture KASAN initialization uses this code to bootstrap shadow mappings before normal memory allocation is available. Generic and software tag modes depend on shadow memory being present for instrumented memory accesses. Vmalloc/vmemmap code can add or remove zero-shadow coverage for large regions.

## Risks
Alignment requirements are strict: `kasan_remove_zero_shadow()` and `kasan_add_zero_shadow()` warn and fail if the memory range is not aligned to `KASAN_MEMORY_PER_SHADOW_PAGE`. Incorrect table sharing or freeing can remove shadow coverage still used by another range. Early allocation failure panics because the shadow must exist before instrumentation is safe.

## Test and Build Signals
The file is selected for generic and software tag KASAN modes in the Makefile. Build coverage depends on `CONFIG_PGTABLE_LEVELS` and architecture page-table APIs. Runtime signals are early boot success, absence of KASAN shadow faults, and correct vmalloc/vmemmap zero-shadow behavior under `CONFIG_KASAN_VMALLOC`.
