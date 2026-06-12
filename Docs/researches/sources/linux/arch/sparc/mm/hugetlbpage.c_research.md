# Research: sources/linux/arch/sparc/mm/hugetlbpage.c

## Purpose
Implements SPARC64 HugeTLB page-table encoding and manipulation. It converts hugepage sizes to architecture TTE bits, allocates or locates huge PTE slots at different page-table levels, and updates MM context accounting and TLB batching when huge mappings change.

## Important APIs/Data Structures
- Mapping helpers: `arch_make_huge_pte`, `hugepage_shift_to_tte`, `huge_tte_to_shift`, `huge_tte_to_size`.
- Page-table helpers: `huge_pte_alloc`, `huge_pte_offset`, `set_huge_pte_at`, `huge_ptep_get_and_clear`.
- Size helpers: `pud_leaf_size`, `pmd_leaf_size`, `pte_leaf_size`.
- Uses `mm->context.hugetlb_pte_count` and `maybe_tlb_batch_add`.

## Control Flow
- TTE encoding and decoding split between sun4u and sun4v because supported page-size bits and huge-level flags differ.
- `arch_make_huge_pte` marks the entry huge, selects the correct size encoding, and on sparc64 optionally toggles ADI metadata via `pte_mkmcd`/`pte_mknotmcd`.
- Allocation and lookup walk the normal page-table hierarchy but stop early when the requested huge size should live at the PUD or PMD level.
- Set/clear operations compute how many base entries the huge mapping spans, update `hugetlb_pte_count`, write or clear the replicated PTE slots, and enqueue TLB-batch invalidation with special handling for synthetic HPAGE_SIZE mappings composed of two real huge pages.

## Dependencies
- Includes MM, hugetlb, pagemap, sysctl, and SPARC pgalloc/TLB/cache/mmu headers.
- Depends on global `tlb_type`, SPARC `_PAGE_SZ*` constants, and ADI-related helpers.

## Integration Points
- Provides the SPARC64 implementation hooks consumed by the generic HugeTLB subsystem.
- Feeds MM context accounting that later influences TSB growth and huge-TLB setup in fault handling and init code.

## Risks
- Page-size encoding differs materially between sun4u and sun4v; mixing the wrong `_PAGE_SZ*` family would create silent MMU corruption.
- The synthetic `HPAGE_SIZE` split behavior means TLB bookkeeping is not a simple one-entry story.

## Test/Build Signals
- Built only with `CONFIG_HUGETLB_PAGE`.
- Useful runtime signals include correct huge-page size reporting, successful PMD/PUD-level allocations, and balanced `hugetlb_pte_count` after map/unmap cycles.
