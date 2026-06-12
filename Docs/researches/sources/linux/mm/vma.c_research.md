# Research: sources/linux/mm/vma.c

## Purpose

`vma.c` implements the core VMA manipulation engine for MMU builds. It handles VMA merging, splitting, shrinking, expansion, munmap gathering/completion, mmap insertion and replacement, brk growth, stack growth, VMA copying for mremap, file interval-tree linking, dirty-tracking decisions, all-lock acquisition for an mm, and unmapped-area search.

## Important APIs/Data Structures

- `struct mmap_state` is the internal state object for `mmap_region()` and tracks the mm, iterator, target range, flags, file, page protection, mmap prepare output, accounting, adjacent VMAs, and unmap state.
- `struct vma_merge_struct`, `struct vma_prepare`, `struct vma_munmap_struct`, `struct unmap_desc`, and `struct unlink_vma_file_batch` are defined in `vma.h` and are the main control structures consumed here.
- Merge APIs include `vma_merge_new_range()`, `vma_expand()`, `vma_shrink()`, `vma_merge_extend()`, and internal `vma_merge_existing_range()`.
- Modify APIs include `vma_modify_flags()`, `vma_modify_name()`, `vma_modify_policy()`, and `vma_modify_flags_uffd()`.
- Unmap APIs include `do_vmi_align_munmap()`, `do_vmi_munmap()`, `__vm_munmap()`, `remove_vma()`, and `unmap_region()`.
- Mapping APIs include `mmap_region()`, `do_brk_flags()`, `insert_vm_struct()`, `copy_vma()`, `unmapped_area()`, and `unmapped_area_topdown()`.
- Locking and accounting helpers include `mm_take_all_locks()`, `mm_drop_all_locks()`, `vma_needs_dirty_tracking()`, and `vma_wants_writenotify()`.

## Control Flow

VMA merging starts by checking policy, flags, file identity, userfaultfd context, anonymous name, anon-vma compatibility, and pgoff continuity. Existing-range modification tries to merge first through `vma_merge_existing_range()`. If merging is impossible and the modified range does not cover the entire VMA, `vma_modify()` splits leading and trailing portions. New-range mapping uses `vma_merge_new_range()` to expand a compatible left or right neighbor, optionally removing the right neighbor, before falling back to allocation.

Structural updates follow a prepare/complete pattern. `vma_prepare()` removes affected VMAs from file and anon interval trees and takes the required locks. The caller changes ranges or stores maple-tree entries. `vma_complete()` reinserts interval-tree entries, stores inserted VMAs, removes deleted VMAs, updates map counts, releases locks, and performs uprobe notifications.

Munmap proceeds in phases. `vms_gather_munmap_vmas()` splits edge VMAs, detaches affected VMAs into a side maple tree, records accounting, and prepares userfaultfd unmap events. `do_vmi_align_munmap()` clears the main VMA tree over the range, then `vms_complete_munmap_vmas()` clears PTEs, updates mm counters, removes VMAs, unaccounts memory, optionally downgrades/unlocks the mmap lock, and destroys the side tree.

`mmap_region()` validates MDWE and architecture flags, marks writable file mappings, then calls `__mmap_region()`. Setup gathers overlapping VMAs and performs accounting. Optional `.mmap_prepare()` can alter file, flags, protection, operations, private data, and mmap actions. The code then attempts merge, allocates a new VMA if needed, completes unmapping/accounting, handles soft-dirty and mlock state, and completes mmap actions for newly allocated mappings.

Stack and brk growth paths use the same VMA iterator and accounting primitives. `expand_upwards()` and `expand_downwards()` enforce guard gaps, stack limits, mlock limits, hugepage-only restrictions, anon-vma preparation, interval-tree updates, and perf mmap notifications.

## Dependencies

The file includes `"vma_internal.h"` and `"vma.h"`, pulling in maple tree, rmap, mempolicy, hugetlb, khugepaged, KSM, security, userfaultfd, uprobes, TLB, page-table, and core MM dependencies. Behavior is gated by `CONFIG_DEBUG_VM_MAPLE_TREE`, `CONFIG_DEBUG_VM_RB`, `CONFIG_STACK_GROWSUP`, and architecture-specific validation hooks.

## Integration Points

This is the central integration point for `mmap()`, `munmap()`, `mprotect()`-like VMA modifications, userfaultfd registration, mremap copying, brk growth, stack faults, file-backed interval trees, anon-vma interval trees, uprobes, KSM, khugepaged, perf mmap notifications, memory policy, security overcommit accounting, and maple-tree VMA storage.

## Risks

Most risks are around ordering and rollback. Merge and munmap paths must avoid visible inconsistent VMA trees, preserve sticky flags, keep anon-vma interval trees synchronized with range updates, and avoid removing VMAs with close hooks when merge semantics cannot honor them. Munmap has a point of no return after the maple tree is cleared. `mmap_prepare()` can change mapping metadata before insertion, so abort paths must unaccount memory and release replaced file references. Stack growth must prevent guard-gap violations and address-space underflow/overflow. Lock ordering in `mm_take_all_locks()` is expensive and signal-interruptible.

## Test/Build Signals

Debug builds with `CONFIG_DEBUG_VM_MAPLE_TREE` enable `validate_mm()` and extra consistency checks. Runtime warnings appear through `VM_WARN_ON_VMG`, `VM_WARN_ON`, and maple-tree debug assertions. Strong coverage should exercise VMA merge cases, split failures, munmap of partial and full VMAs, MAP_FIXED replacement aborts, file-backed mappings with close hooks, `.mmap_prepare()` action success and failure, userfaultfd range modification, mremap `copy_vma()`, brk growth, stack expansion, top-down and bottom-up unmapped-area search, MDWE denial, and all-lock acquisition interrupted by signals.
