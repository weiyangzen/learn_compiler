# Research: sources/linux/arch/powerpc/include/asm/nohash/hugetlb-e500.h

## Purpose
Provides the minimal Book3E/e500 hugepage hooks needed to validate hugepage size selections and encode the selected translation size into a PTE.

## Important APIs/data structures
- `flush_hugetlb_page()` is declared for architecture-specific TLB invalidation.
- `check_and_get_huge_psize()` rejects non-power-of-four shifts and translates valid shifts through `shift_to_mmu_psize()`.
- `arch_make_huge_pte()` updates `_PAGE_PSIZE_MSK` based on the requested hugepage shift.

## Control flow
Hugepage setup code first validates the requested shift, then rewrites the page-size bits in an existing PTE before installation. Flush handling is delegated to the external invalidation routine.

## Dependencies
Relies on Book3E page-size encoding constants `_PAGE_PSIZE_SHIFT`, `_PAGE_PSIZE_SHIFT_OFFSET`, and `_PAGE_PSIZE_MSK`, plus `shift_to_mmu_psize()` from the MMU layer.

## Integration points
Consumed by e500 hugeTLB code paths that need architecture-specific validation and PTE encoding.

## Risks
The size check is intentionally narrow: odd shifts are rejected because the format expects powers of four. Wrong bit packing would silently create a huge PTE with the wrong hardware size.

## Test/build signals
Signals include e500 hugepage builds and runtime creation of huge mappings with correct TLB flushing and page-size selection.
