# Research: sources/linux/arch/mips/include/asm/pgtable-32.h

## Purpose
This header defines the 32-bit MIPS page-table geometry and much of the 32-bit PTE encoding policy. It explains how Linux’s logical page-table levels fold onto a two-level physical layout and adjusts that layout for huge-page support and special physical-address modes such as XPA or 36-bit addressing.

## Important APIs/Data Structures
Important definitions include `PGDIR_SHIFT`, `PGDIR_SIZE`, `PTRS_PER_PGD`, `PTRS_PER_PTE`, `USER_PTRS_PER_PGD`, `VMALLOC_START`, `VMALLOC_END`, `PKMAP_BASE`, and `PKMAP_END`. Key helpers are `pmd_none`, `pmd_bad`, `pmd_present`, `pmd_clear`, `pte_pfn`, `pfn_pte`, `pfn_pmd`, and the swap-encoding macros `__swp_type`, `__swp_offset`, `__swp_entry`, `__pte_to_swp_entry`, and `__swp_entry_to_pte`.

## Control Flow
The logic is mostly compile-time specialization. Kconfig selects among normal 32-bit PFN packing, split high/low PTE packing for 64-bit physical addresses on MIPS32, or XPA-specific layouts. Huge-page support changes `PGDIR_SHIFT`, table orders, and `PTRS_PER_PTE` to preserve hardware-compatible huge mappings. Swap-entry encoding also forks by CPU family so software-only bits avoid clashing with hardware TLB bits.

## Dependencies
The file depends on address-space and page primitives from `asm/addrspace.h` and `asm/page.h`, fixmap/cache interfaces, generic no-PMD page-table support, and config symbols such as `CONFIG_MIPS_HUGE_TLB_SUPPORT`, `CONFIG_XPA`, `CONFIG_PHYS_ADDR_T_64BIT`, and `CONFIG_CPU_R3K_TLB`.

## Integration Points
This header is pulled in through the architecture-level `asm/pgtable.h` when `CONFIG_32BIT` is set. Generic MM code then uses its constants and helpers to size tables, encode PFNs, recognize empty PMDs, and serialize swap entries.

## Risks
The largest risks are configuration-sensitive bit packing and size calculations. A mismatch between software PFN encoding and the hardware EntryLo format would corrupt mappings. Huge-page support also deliberately wastes half of each PTE page in one configuration, so maintenance mistakes here can create subtle address-coverage bugs.

## Test/Build Signals
Successful compilation across 32-bit MIPS variants is the first signal because many code paths are gated by config combinations. Runtime signals would include stable boot-time paging, working swap encoding/decoding, and huge-page behavior on platforms that enable the related Kconfig options.
