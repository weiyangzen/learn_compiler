# Research: sources/linux/arch/xtensa/include/asm/tlb.h

## Purpose
- Provides the thin Xtensa wrapper around generic Linux TLB gather logic and declares a local TLB sanity checker.

## Important APIs/Data Structures
- `__pte_free_tlb()` and `check_tlb_sanity()`.

## Control Flow
- The only local policy is that freeing a PTE during TLB teardown delegates directly to `pte_free((tlb)->mm, pte)`.

## Dependencies
- Depends on Xtensa cache and page headers plus `asm-generic/tlb.h`.

## Integration Points
- Used by generic MM teardown code and by optional debug return-to-user checks in `entry.S`.

## Risks
- Even the small wrapper matters because TLB gather/free behavior must match the page-table layout defined in `pgtable.h`.

## Test/Build Signals
- Build signal is successful generic MM compilation.
- Runtime signals are correct PTE freeing and, when enabled, no TLB sanity warnings.
