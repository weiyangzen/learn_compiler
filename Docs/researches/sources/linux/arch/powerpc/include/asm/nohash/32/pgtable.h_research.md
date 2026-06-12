# Research: sources/linux/arch/powerpc/include/asm/nohash/32/pgtable.h

## Purpose
Defines the 32-bit nohash page-table geometry, virtual address layout, PMD/PTE interpretation rules, and swap-entry encoding for PowerPC nohash MMUs.

## Important APIs/data structures
- Geometry macros such as `PTE_INDEX_SIZE`, `PGDIR_SHIFT`, `PTRS_PER_PTE`, `PTRS_PER_PGD`, `PTE_TABLE_SIZE`, and `PGD_TABLE_SIZE` define the two-level layout.
- Virtual-space macros define `FIXADDR_TOP`, `IOREMAP_*`, and `VMALLOC_*`.
- `pmd_none()`, `pmd_bad()`, `pmd_present()`, `pmd_clear()`, `pmd_pfn()`, and `pmd_page()` expose PMD semantics.
- Swap helpers `__swp_type()`, `__swp_offset()`, `__pte_to_swp_entry()`, and `_PAGE_SWP_EXCLUSIVE` encode non-present PTEs.

## Control flow
The header mainly supplies constants and inline accessors. Runtime code uses compile-time selection to include one of `pte-44x.h`, `pte-e500.h`, or `pte-8xx.h`, then computes indices, allocates vmalloc/ioremap space, and interprets PMD/PTE contents through these helpers.

## Dependencies
Includes `asm-generic/pgtable-nopmd.h`, scheduling/thread definitions, `asm/mmu.h`, optional `asm/kasan.h`, and one of the CPU-specific PTE headers.

## Integration points
This is the 32-bit half of `asm/nohash/pgtable.h` and feeds generic PowerPC paging, vmalloc/ioremap setup, swap entry handling, and architecture-specific miss paths.

## Risks
Index geometry and virtual-layout constants must match the active page size and MMU family. The Book-E exception where PMDs hold lowmem virtual addresses rather than physical addresses is easy to misuse.

## Test/build signals
Signals include successful 32-bit nohash builds across 44x/e500/8xx variants, plus runtime exercise of vmalloc/ioremap, swap encode/decode, and PMD walks.
