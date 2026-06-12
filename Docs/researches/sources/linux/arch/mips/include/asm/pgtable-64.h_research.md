# Research: sources/linux/arch/mips/include/asm/pgtable-64.h

## Purpose
This header defines the 64-bit MIPS page-table topology, invalid-table sentinels, PFN/PTE conversions, and swap-entry encoding. It supports multiple page sizes and multiple effective page-table depths by folding levels when possible.

## Important APIs/Data Structures
Core definitions include `PGDIR_SHIFT`, `PMD_SHIFT`, `PUD_SHIFT`, `PTRS_PER_PGD`, `PTRS_PER_PUD`, `PTRS_PER_PMD`, `PTRS_PER_PTE`, `USER_PTRS_PER_PGD`, `VMALLOC_START`, and `VMALLOC_END`. It defines local `pud_t` and `pmd_t` types when those levels are not folded, plus helpers such as `p4d_none`, `p4d_bad`, `p4d_present`, `p4d_clear`, `pud_none`, `pud_bad`, `pud_present`, `pud_clear`, `pmd_none`, `pmd_bad`, `pmd_present`, `pmd_clear`, `pte_pfn`, `pfn_pte`, `pfn_pmd`, and `mk_swap_pte`.

## Control Flow
Most behavior is selected at preprocess time from `CONFIG_PGTABLE_LEVELS`, page-size options, and `CONFIG_MIPS_VA_BITS_48`. The file computes how many physical levels exist, assigns table orders, and chooses the correct invalid-table sentinel for each level. Runtime helper flow is simple: higher-level entries are considered empty when they point to statically allocated invalid tables, and swap PTEs are encoded into dedicated bit fields with one borrowed exclusive bit.

## Dependencies
Dependencies include `linux/compiler.h`, `linux/linkage.h`, MIPS address and page headers, fixmap/cache definitions, and the appropriate `asm-generic/pgtable-no*` folding header. It also expects supporting globals such as `invalid_pte_table`, `invalid_pmd_table`, and `invalid_pud_table`.

## Integration Points
`asm/pgtable.h` includes this header for `CONFIG_64BIT`. The rest of the MM subsystem consumes the exported geometry constants and helper predicates when walking page tables, setting up vmalloc, and encoding swap entries.

## Risks
The risk surface is mostly in the number of supported layout combinations. Table-order math changes with page size and VA width, so any maintenance bug can alter address coverage or memory overhead. The use of invalid-table sentinels also means raw pointer corruption can masquerade as a present entry.

## Test/Build Signals
Compile-time signals are strong because unsupported folding combinations fail through missing generic hooks or bad type assumptions. Runtime signals would include correct vmalloc placement, successful page-table walking on 64-bit kernels, and correct swap restore behavior using the local encoding macros.
