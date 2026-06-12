# Research: sources/linux/arch/s390/mm/gmap_helpers.c

## Purpose
Provides helper routines for s390 guest-mapping (`gmap`) userspace memory management: discard swapped entries, zap ranges, mark PTEs as unused, and disable COW zero-page sharing.

## Important APIs/Data Structures
- Exported helpers: `gmap_helper_zap_one_page()`, `gmap_helper_discard()`, `gmap_helper_try_set_pte_unused()`, `gmap_helper_disable_cow_sharing()`.
- `ptep_zap_softleaf_entry()`: decrements swap or migration counters and releases the encoded softleaf entry.
- `find_zeropage_ops` / `find_zeropage_pte_entry()`: page-walk callbacks that locate shared zero pages.
- MM/page-table primitives: `get_locked_pte()`, `zap_vma_range()`, `walk_page_range_vma()`, `handle_mm_fault(FAULT_FLAG_UNSHARE)`.

## Control Flow
Single-page and range discard helpers require the mmap lock and either clear a swapped PTE directly or call `zap_vma_range()` over non-hugetlb VMAs. `gmap_helper_try_set_pte_unused()` performs a manual page-table descent, then opportunistically sets `_PAGE_UNUSED` under a `spin_trylock()` to avoid deadlocking with notifier paths that invert `ptl`/`mmu_lock` ordering. `gmap_helper_disable_cow_sharing()` flips the mm context policy and repeatedly walks VMAs for zeropage-backed entries; each match is turned into a real anonymous page by invoking a remote unshare fault.

## Dependencies
- Generic MM/VMA iteration, page walking, swap, KSM, hugetlb, and mmap locking.
- s390-specific softleaf encoding helpers from `asm/gmap_helpers.h`.
- `mm->context.allow_cow_sharing` is an architecture/MM contract relied on by the zero-page unsharing logic.

## Integration Points
- Intended for KVM guest-memory management and unmap/discard flows.
- Ties into core swap accounting and mm fault handling rather than maintaining its own shadow state.
- Exposed as GPL symbols for other arch/KVM components.

## Risks
- The `_PAGE_UNUSED` optimization intentionally trades completeness for lock-order safety; pages can still swap normally if the lock is contended.
- Zeropage unsharing relies on subtle guarantees from the core MM around page-table removal and future zeropage insertion.
- Manual page-table descent must stay aligned with current leaf/nonleaf semantics.

## Test/Build Signals
- Comments document the locking contract in detail, which is a strong maintenance signal.
- No explicit selftests appear here; correctness is observed through KVM/unmap behavior and absence of deadlocks.
- Exported symbols indicate live integration with external guest-mapping code paths.
