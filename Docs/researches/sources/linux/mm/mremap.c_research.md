# Research: sources/linux/mm/mremap.c

## Purpose

`mremap.c` implements `mremap(2)` and the internal machinery for resizing or moving VMAs and their page tables. It handles in-place expansion/shrink, fixed moves, opportunistic moves to new unmapped space, multi-VMA fixed moves, `MREMAP_DONTUNMAP`, hugetlb constraints, userfaultfd notifications, memory accounting, rmap safety, and rollback when page-table moves fail.

## Important APIs/Data Structures

- Syscall and top-level logic: `SYSCALL_DEFINE5(mremap, ...)`, `do_mremap()`, `check_mremap_params()`, and `check_prep_vma()`.
- Remap execution: `mremap_at()`, `mremap_to()`, `expand_vma()`, `expand_vma_in_place()`, `shrink_vma()`, `move_vma()`, and `remap_move()`.
- Page-table movement: `move_page_tables()`, `move_ptes()`, `move_pgt_entry()`, PMD/PUD move helpers, and hugetlb move helpers.
- State containers: `struct vma_remap_struct`, `enum mremap_type`, and `struct pagetable_move_control`.
- Key flags and integration state include `MREMAP_FIXED`, `MREMAP_MAYMOVE`, `MREMAP_DONTUNMAP`, `VM_ACCOUNT`, `VM_LOCKED`, `VM_DONTEXPAND`, `VM_PFNMAP`, `VMA_SEALED_BIT`, userfaultfd contexts, and VMA iterator invalidation state.

## Control Flow

The syscall strips pointer tags from the old address but intentionally leaves the new address tagged so invalid aliases are rejected by normal range checks. `do_mremap()` page-aligns lengths, validates flags and ranges, takes the mmap write lock, checks map-count headroom for possible VMA splits, and then either runs a move-only multi-VMA path or looks up a single source VMA.

`check_prep_vma()` verifies that a source VMA exists, is not sealed, satisfies hugetlb alignment rules, computes the resize type and delta, rejects unsupported duplicate-private mappings, validates `MREMAP_DONTUNMAP`, ensures the requested range stays within the VMA except for shrink semantics, checks `mlock` and virtual-memory expansion limits, and marks whether an expanded locked mapping must be populated after unlock.

For non-fixed operations, `mremap_at()` returns immediately for no-resize, shrinks in place with `do_vmi_munmap()`, or expands. Expansion first tries `expand_vma_in_place()` when the requested range reaches the VMA end and the following virtual range is free. If in-place expansion is impossible and `MREMAP_MAYMOVE` is set, it finds a new area and calls `move_vma()`.

For fixed or `DONTUNMAP` operations, `mremap_to()` unmaps the destination when `MREMAP_FIXED` is used, reloads the source VMA if it was invalidated, optionally shrinks first, checks extra expansion for `DONTUNMAP`, selects the destination with `get_unmapped_area()`, and moves the VMA. `remap_move()` extends this to a fixed move over multiple VMAs while preserving source gaps at the destination when each VMA type allows multi-move.

`move_vma()` prepares the source by checking split hooks and asking KSM to unmerge, charges memory if needed, excludes racing VMA readers, copies or merges the VMA at the destination, and moves page tables with `move_page_tables()`. On failure after a destination VMA exists, `copy_vma_and_data()` moves page-table entries back and adjusts `vrm` so cleanup unmaps the destination. Successful ordinary moves unmap the source with accounting safeguards; successful `MREMAP_DONTUNMAP` keeps the source VMA but clears locked state and removes anon-vma links when appropriate.

`move_page_tables()` handles hugetlb separately, may realign addresses down to PMD boundaries for efficiency, sends MMU notifier invalidation around the move, and iterates PUD/PMD/PTE levels. It tries whole PUD/PMD or huge entry moves first, splits huge PMDs if needed, allocates destination page tables, and falls back to `move_ptes()` for PTE-level movement. `move_ptes()` locks old and new PTE pages, optionally takes rmap locks, clears old PTEs, marks moved entries soft-dirty, handles userfaultfd write-protect markers, installs new PTEs, and flushes the old TLB range when present entries moved.

## Dependencies

This file depends on VMA management, maple-tree iteration, mmap locking, page-table allocation, hugetlb, KSM, rmap locks, mempolicy, security accounting, userfaultfd, MMU notifiers, cache/TLB helpers, leaf/page-table operations, and local MM internals. It relies on helpers such as `copy_vma()`, `do_vmi_munmap()`, `vma_merge_extend()`, `get_unmapped_area()`, `may_expand_vm()`, `security_vm_enough_memory_mm()`, and `fixup_hugetlb_reservations()`.

## Integration Points

`mremap()` integrates with `mseal()` by rejecting sealed source VMAs and relying on destination unmap checks for sealed target ranges. It interacts with `mmu_notifier.c` during page-table moves, `mmu_gather` and unmap internals during shrink/source cleanup, userfaultfd remap/unmap notifications, KSM unmerge behavior, hugetlb reservation repair, memory accounting/statistics, and filesystem or anonymous rmap traversal.

## Risks

- Moving page tables without the right rmap locks can let rmap walkers miss both old and new PTEs.
- Partial move failure requires careful rollback; otherwise pages may be double-mapped, lost, or unmapped from the wrong VMA.
- `MREMAP_DONTUNMAP` has unusual semantics because the source VMA remains but no longer owns the moved page tables.
- Fixed moves can invalidate the source VMA when source and destination are related, so lookups and VMA iterators must be refreshed.
- Map-count headroom checks are conservative but necessary because split/merge behavior can create additional VMAs before cleanup.
- Hugetlb remaps reject expansion and require hugepage alignment because reservation splitting is not supported here.
- Userfaultfd notification requires preserving correct unmap/remap completion behavior after success and failure.

## Test/Build Signals

Build signals include hugetlb, THP PMD/PUD move support, userfaultfd, KSM, mempolicy, MMU notifiers, and architectures with or without page-table move support. Runtime signals include shrinking and expanding mappings, in-place and moved expansion, fixed moves over one and multiple VMAs, overlap rejection, sealed VMA rejection, `MREMAP_DONTUNMAP` behavior, rollback under forced allocation failure, userfaultfd remap notifications, hugetlb alignment failures, and absence of rmap/TLB/debug-VM warnings.
