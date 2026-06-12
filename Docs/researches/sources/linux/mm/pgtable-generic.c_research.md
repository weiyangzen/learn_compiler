# Research: sources/linux/mm/pgtable-generic.c

## Purpose

`pgtable-generic.c` supplies generic fallback implementations for page-table operations that architectures may override. It handles bad entry clearing, PTE/PMD access-bit updates and TLB flushing, transparent hugepage page-table deposit/withdraw, lockless PTE mapping helpers, and optional asynchronous freeing of kernel page tables.

## Important APIs and Data Structures

- Bad entry handlers: `pgd_clear_bad()`, `p4d_clear_bad()`, `pud_clear_bad()`, and `pmd_clear_bad()`.
- PTE operations: `ptep_set_access_flags()`, `ptep_clear_flush_young()`, and `ptep_clear_flush()`.
- THP PMD/PUD operations: `pmdp_set_access_flags()`, `pmdp_clear_flush_young()`, `pmdp_huge_clear_flush()`, `pudp_huge_clear_flush()`, `pmdp_invalidate()`, `pmdp_invalidate_ad()`, and `pmdp_collapse_flush()`.
- THP page-table storage helpers: `pgtable_trans_huge_deposit()`, `pgtable_trans_huge_withdraw()`, and `pte_free_defer()`.
- PTE mapping helpers: `__pte_offset_map()`, `pte_offset_map_ro_nolock()`, `pte_offset_map_rw_nolock()`, and `pte_offset_map_lock()`.
- Optional async kernel page-table free state: `kernel_pgtable_work` and `pagetable_free_kernel()`.

## Control Flow

Bad-entry handlers report architecture-specific errors through `p?d_ERROR()` and clear the offending entry. Access-flag helpers compare the current entry with a requested entry, update when changed, and flush the relevant TLB range or page as required.

THP helpers operate on aligned PMD/PUD ranges and enforce invariants with `VM_BUG_ON()` or `VM_WARN_ON_ONCE()`. Deposit and withdraw maintain a FIFO list of preallocated PTE pages attached to huge PMDs under the PMD lock.

`__pte_offset_map()` enters an RCU read-side section, reads the PMD using `pmdp_get_lockless()`, rejects none, non-present, huge, or bad PMDs, and returns a mapped PTE pointer. On selected configurations, interrupts are disabled around split low/high PMD reads to avoid mismatched halves. The lock variants derive the proper page-table lock from the captured PMD value; `pte_offset_map_lock()` retries if the PMD changed after locking.

When `CONFIG_ASYNC_KERNEL_PGTABLE_FREE` is enabled, `pagetable_free_kernel()` queues page-table descriptors on a global list and schedules work. The worker invalidates IOMMU SVA KVA range state and frees descriptors asynchronously.

## Dependencies

The file depends on generic page-table, swap, hugetlb, MM inline, IOMMU, page allocation, and architecture TLB interfaces. Large parts are gated by `CONFIG_TRANSPARENT_HUGEPAGE`, architecture override macros such as `__HAVE_ARCH_PTEP_SET_ACCESS_FLAGS`, `CONFIG_GUP_GET_PXX_LOW_HIGH`, `CONFIG_PREEMPT_RCU`, and `CONFIG_ASYNC_KERNEL_PGTABLE_FREE`.

## Integration Points

Page fault handlers, reclaim, migration, GUP, khugepaged, and page-table walkers rely on these generic helpers when an architecture does not provide custom versions. `pte_offset_map_lock()` and related helpers are especially important integration points because they define the safe pattern for accessing PTE tables that can be concurrently removed or replaced by THP mappings.

## Risks

TLB flushing semantics are central: skipping or narrowing flushes incorrectly can leave stale writable or accessible translations. Lockless PMD reads are architecture-sensitive, especially on split PMD representations. `pte_offset_map()` returns a PTE pointer protected only by RCU, so callers must not modify entries without later acquiring and validating the proper lock. THP deposit/withdraw assumes the PMD lock is held. Async page-table freeing must preserve ordering with IOMMU invalidation and deferred users.

## Test and Build Signals

Compile coverage should include architecture fallback paths, THP-enabled and THP-disabled builds, folded page-table levels, GUP low/high PMD configurations, and async kernel page-table free. Runtime signals include `VM_BUG_ON`, `VM_WARN_ON_ONCE`, bad entry error macros, TLB shootdown behavior, THP collapse/split correctness, and absence of use-after-free in concurrent page-table walks.
