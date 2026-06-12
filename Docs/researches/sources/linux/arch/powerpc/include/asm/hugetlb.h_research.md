# Research: sources/linux/arch/powerpc/include/asm/hugetlb.h

## Purpose
Provides the PowerPC architecture hooks for hugepage support. It glues generic hugetlb code to the platform-specific MMU model and huge PTE update semantics.

## Important APIs/Data Structures
- `hugepages_supported()` reports whether hugepages are enabled and implemented on the current build.
- `hugetlbpage_init_defaultsize()` initializes the default hugepage size.
- `is_hugepage_only_range()` checks whether an address range is constrained to hugepages on hash-MMU systems.
- `set_huge_pte_at()`, `huge_ptep_get_and_clear()`, `huge_ptep_clear_flush()`, and `huge_ptep_set_access_flags()` are the key PTE hooks.

## Control Flow
- Build configuration selects the underlying MMU-specific subheader for Book3S-64, e500, or 8xx.
- `hugepages_supported()` first honors the global `hugetlb_disabled` switch, then checks `HPAGE_SHIFT`.
- Hash-MMU-only-range checks are conditional on `CONFIG_PPC_64S_HASH_MMU` and `!radix_enabled()`.
- Clearing a huge PTE uses `pte_update()`, then explicit hugetlb flush logic.

## Dependencies
- Depends on platform-specific hugetlb subheaders and generic `asm-generic/hugetlb.h`.
- Uses MMU helpers like `radix_enabled()`, `huge_page_size()`, and `hstate_vma()`.

## Integration Points
- Generic hugetlb page fault, mapping, and unmapping code uses these hooks.
- PPC hash/radix MMU behavior is selected through the range-check and architecture-specific subheaders.

## Risks
- Hugepage code is sensitive to MMU mode differences; hash-only assumptions must not leak into radix paths.
- PTE clear/flush ordering bugs cause stale translations or incorrect access permissions.

## Test/Build Signals
- Compile-time coverage spans multiple PPC MMU families.
- Runtime validation needs hugepage map/unmap, protection changes, and hash-vs-radix behavioral checks.
