# Research: sources/linux/arch/powerpc/mm/book3s64/radix_hugetlbpage.c

## Purpose
Supplies radix-MMU hugetlb TLB-management and protection-commit helpers for Book3S64. Compared with the hash implementation, this file is intentionally narrow and focuses on flushing and permission-update sequencing.

## Important APIs/Data Structures
- `radix__flush_hugetlb_page()` and `radix__local_flush_hugetlb_page()`: single-page hugetlb flush helpers.
- `radix__flush_hugetlb_tlb_range()`: range flush helper that can also invalidate page-walk cache state for large ranges.
- `radix__huge_ptep_modify_prot_commit()`: radix-specific huge-PTE permission commit logic.
- `struct hstate *` and `hstate_get_psize()`: used to derive the radix page size for the hugetlb mapping.

## Control Flow
Each flush helper derives the hugetlb page size from the VMA's backing `hstate` and then calls the matching radix TLB invalidation routine. The range helper chooses between a page-walk-cache flush and a normal TLB-range flush based on whether the range spans at least one `PUD_SIZE`, then notifies secondary TLB consumers. The protection commit path handles the POWER9 nest-MMU caveat: when permissions are being relaxed on pre-ARCH_31 hardware and the MM has active coprocessors, it flushes the hugetlb entry before installing the new PTE.

## Dependencies
- Called from `hugetlbpage.c` when `huge_ptep_modify_prot_commit()` detects radix mode.
- Uses radix TLB primitives declared elsewhere but does not depend on any other listed file for internal state.
- Shares the coprocessor-count heuristic with `radix_pgtable.c`, which implements the same issue for base-page PTEs.

## Integration Points
- Generic hugetlb code uses this file's helpers as the radix-mode backend for flushes and permission commits.
- `mmu_notifier_arch_invalidate_secondary_tlbs()` integration ensures accelerator or secondary-TLB users observe hugetlb invalidations.

## Risks
- The file encodes a specific POWER9 NMMU hazard, so removing the pre-flush on permission relaxation would create stale-access bugs for attached coprocessors.
- Choosing between ordinary TLB and page-walk-cache invalidation is range-size sensitive; too small a flush would leave stale walk-cache state behind.

## Test/Build Signals
- There are no exports here; the signals are behavioral through correct hugetlb invalidation and permission updates under radix mode.
- The file is small enough that build coverage is mostly determined by whether radix plus hugetlb support are enabled.
