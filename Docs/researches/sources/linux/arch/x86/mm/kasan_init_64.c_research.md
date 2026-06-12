# Research: sources/linux/arch/x86/mm/kasan_init_64.c

## Purpose
Bootstraps 64-bit x86 KASAN shadow mappings. It first installs a minimal early shadow covering all accesses needed during early boot, then replaces that with populated shadow backing for mapped RAM, vmalloc, CPU entry area segments, and the kernel image.

## Important APIs/data structures
- Early allocator: `early_alloc()`.
- Page-table population walkers: `kasan_populate_pmd/pud/p4d/pgd()`, `kasan_populate_shadow()`.
- Early-shadow setup: `kasan_early_init()`, `kasan_map_early_shadow()`, `kasan_early_p4d_populate()`.
- Full init: `kasan_init()`, `kasan_populate_shadow_for_vaddr()`.
- Helpers: `map_range()`, `clear_pgds()`, `kasan_shallow_populate_pgds()`, `kasan_mem_to_shadow_align_{down,up}()`.
- Data/state: `tmp_p4d_table`, external `pfn_mapped[]`.

## Control flow
`kasan_early_init()` fills static early shadow PTE/PMD/PUD/P4D tables so the entire KASAN shadow range initially points to a single early shadow page, then installs that mapping into both `early_top_pgt` and `init_top_pgt`.

`kasan_init()` copies the boot page table, handles the special 5-level case where `KASAN_SHADOW_END` shares a PGD with unrelated kernel mappings, switches CR3 to the temporary table, clears old PGDs in the shadow range, and incrementally replaces early shadow coverage with real shadow backing. It maps shadow for each mapped RAM range from `pfn_mapped[]`, preps vmalloc either shallowly or fully depending on `CONFIG_KASAN_VMALLOC`, handles the shared part of the CPU entry area separately, maps kernel text/data shadow, then restores `init_top_pgt`, write-protects the early shadow page, and calls `kasan_init_generic()`.

## Dependencies
- memblock allocator, x86 page-table helpers, TLB flushing, early top-level page tables.
- KASAN generic interfaces and shadow-address translation macros.
- `pfn_mapped[]` from shared x86 MM init and CPU entry area constants.
- Page-size CPU features for optional huge shadow mappings.

## Integration points
- Runs as the x86-64 KASAN-specific bootstrap before generic KASAN finalization.
- Depends on the direct-map ranges created by early MM init.
- Coordinates with vmalloc synchronization behavior on 4-level paging by shallow-populating PGDs/P4Ds where needed.

## Risks
- Shadow address space overlaps with other top-level mappings near `KASAN_SHADOW_END`, so the temporary PGD/P4D copying rules are easy to get wrong.
- Incorrect early/full shadow transitions can silently poison all later memory-debugging results.
- The code intentionally treats CPU entry area per-CPU regions differently to avoid mapping an enormous sparse range; that split must stay aligned with entry-area layout rules.

## Test/build signals
- Config-sensitive to `CONFIG_KASAN_VMALLOC`, 4-level vs 5-level paging, and hugepage CPU features.
- Runtime signals include boot-time KASAN crashes or shadow faults if mappings are incomplete.
- Validation typically comes from successful KASAN-enabled boots plus allocator/vmalloc/CPU-entry-area sanitizer coverage tests.
