# Research: sources/linux/arch/sh/include/asm/pgtable.h

## Purpose
Builds the top-level SH page-table API by selecting the level layout and exposing update and permission helpers.

## Important APIs/Data Structures
- Primary callable routines include `paging_init`, `__update_cache`, `__update_tlb`, `update_mmu_cache_range`, `page_table_range_init`, `__pte_access_permitted`, `pte_access_permitted`.
- Important macros and constants include `__ASM_SH_PGTABLE_H`, `NEFF`, `NEFF_SIGN`, `NEFF_MASK`, `NPHYS`, `NPHYS_SIGN`, `NPHYS_MASK`, `PGDIR_SIZE`, ....
- Direct include dependencies visible in the file are `<asm/pgtable-3level.h>`, `<asm/pgtable-2level.h>`, `<asm/page.h>`, `<asm/mmu.h>`, `<asm/addrspace.h>`, `<asm/fixmap.h>`, `<asm/pgtable_32.h>`.

## Control Flow
- The file's executable flow is concentrated in `paging_init`, `__update_cache`, `__update_tlb`, `update_mmu_cache_range`, `page_table_range_init`, `__pte_access_permitted`, ..., which are the main entry points other SH code reaches.
- Runtime flow normally enters through generic MM helpers, which then use these macros and inline helpers while building, tearing down, or validating mappings.

## Dependencies
- Direct include dependencies are `<asm/pgtable-3level.h>`, `<asm/pgtable-2level.h>`, `<asm/page.h>`, `<asm/mmu.h>`, `<asm/addrspace.h>`, `<asm/fixmap.h>`, `<asm/pgtable_32.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_29BIT`, `CONFIG_X2TLB`.
- Cross-file linkage is visible through extern declarations like `__update_cache`, `__update_tlb`, `paging_init`, `page_table_range_init`.

## Integration Points
- Generic MM code reaches this header through the standard page-table API and expects the SH implementation to match the chosen MMU geometry.
- The cache and TLB update hooks tie this header directly to the SH fault, mapping, and TLB maintenance code.

## Risks
- Page-table definition bugs corrupt translation state and tend to fail late in boot, on mmap-heavy workloads, or during fault handling.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `paging_init`, `__update_cache`, `__update_tlb`, `update_mmu_cache_range`, `page_table_range_init`, `__pte_access_permitted`, ....
- Boot, mmap activity, fork/exec, and page-fault-heavy workloads are the best signals that the mapping definitions remain coherent.
- File shape signal: this header is 145 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
