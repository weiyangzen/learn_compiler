# Research: sources/linux/arch/powerpc/include/asm/book3s/64/radix-4k.h

## Purpose
Defines radix page-table geometry for PPC64 kernels using 4K base pages. It captures the index widths and fragment sizing used by the radix tree walker.

## Important APIs/Data Structures
Important macros are `RADIX_PTE_INDEX_SIZE`, `RADIX_PMD_INDEX_SIZE`, `RADIX_PUD_INDEX_SIZE`, `RADIX_PGD_INDEX_SIZE`, `RADIX_PTE_FRAG_SIZE_SHIFT/NR`, and `RADIX_PMD_FRAG_SIZE_SHIFT/NR`.

## Control Flow
There is no executable logic; compile-time constants describe a 13/9/9/9 tree where one page maps 2MB at the PTE level and a 64KB PGD covers the top level.

## Dependencies
Depends on surrounding radix pgtable code consuming the constants consistently. It is selected indirectly by `radix.h` when 4K base pages are configured.

## Integration Points
Forms the geometry foundation for radix-mode page-table allocation, address shifting, vmemmap sizing, and TLB invalidation helpers elsewhere in the PPC64 MM stack.

## Risks
Any incorrect width or fragment constant would corrupt address translation math across radix mode. Because the file is pure constants, review discipline is the main protection.

## Test/Build Signals
Build signal is successful radix-mode compilation on 4K-page configs. Runtime validation comes indirectly from correct page-table walking and mapping behavior on radix kernels.
