# Research: sources/linux/arch/arc/include/asm/pgtable-bits-arcv2.h

## Purpose
Defines ARC MMU page-table bit assignments, default page protections, and swap-entry encodings for software-managed TLBs.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Most behavior is compile-time. Cacheability and huge-page bits depend on `CONFIG_ARC_CACHE_PAGES` and `CONFIG_ARC_MMU_V4`. Inline `pte_*` helpers mutate bitfields, while `pte_modify()` preserves accessed/dirty/special state across protection updates.

## Dependencies
- Includes: <asm/hugepage.h>

## Integration Points
Consumed by the ARC MMU layer through `asm/pgtable.h`; its bit layout must match TLB hardware expectations and the swap encoding used by generic MM.

## Risks
Bit reuse is tight: `_PAGE_DIRTY` doubles as `_PAGE_SWP_EXCLUSIVE`, and any drift from hardware TLB format or generic swap expectations breaks fault handling subtly.

## Test/Build Signals
Validated indirectly by MMU builds, page-fault handling, transparent huge page builds, and any configuration that exercises `update_mmu_cache_range()`.
