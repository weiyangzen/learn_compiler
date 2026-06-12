# Research: sources/linux/mm/mprotect.c

## Purpose

`mprotect.c` implements `mprotect(2)`, `pkey_mprotect(2)`, protection-key allocation/freeing, and the lower-level page-table machinery that changes permissions for ranges of PTEs, PMDs, PUDs, and hugetlb mappings. It updates VMA flags, recalculates page protections, coordinates TLB flushing through `mmu_gather`, and preserves special semantics for COW, NUMA balancing, soft-dirty tracking, and userfaultfd write protection.

## Important APIs/Data Structures

- Syscalls: `mprotect`, `pkey_mprotect`, `pkey_alloc`, and `pkey_free`.
- Core protection APIs: `change_protection()`, `mprotect_fixup()`, and internal `do_mprotect_pkey()`.
- Page-table walkers: `change_pte_range()`, `change_pmd_range()`, `change_pud_range()`, `change_p4d_range()`, and `change_protection_range()`.
- PTE writability helpers: `can_change_pte_writable()`, `can_change_private_pte_writable()`, `can_change_shared_pte_writable()`, and batching helpers for folios.
- Important data and flags include `struct mmu_gather`, `struct vma_iterator`, `struct vm_area_struct`, `vm_flags_t`, `vma_flags_t`, `pgprot_t`, `MM_CP_*`, `VM_ACCESS_FLAGS`, `VMA_SEALED_BIT`, protection keys, softleaf swap entries, and userfaultfd write-protect markers.

## Control Flow

`do_mprotect_pkey()` performs syscall-level validation: it strips pointer tags, checks growth flags, page alignment, length rounding, architecture protection validity, and pkey allocation state. It takes the mmap write lock, finds the first VMA covering the range, expands the range for `PROT_GROWSDOWN` or `PROT_GROWSUP` when requested, initializes an `mmu_gather`, and iterates contiguous VMAs until the requested end address.

For each VMA, `do_mprotect_pkey()` computes new VMA flags from the requested protection and pkey, applies `READ_IMPLIES_EXEC` when appropriate, verifies that requested access does not exceed `VM_MAY*` permissions, checks deny-write-exec policy, lets architecture and LSM hooks validate the change, invokes optional `vm_ops->mprotect()`, and calls `mprotect_fixup()`.

`mprotect_fixup()` rejects sealed VMAs, handles no-op flag changes, performs PFN permission checks for PROT_NONE on PFN-mapped VMAs, accounts for private writable mappings that need commit charge, modifies or splits/merges the VMA through `vma_modify_flags()`, starts VMA write exclusion, resets flags, recalculates `vm_page_prot`, and calls `change_protection()`. It then adjusts memory accounting, optionally prefaults private locked mappings that became writable, updates VM statistics, and emits `perf_event_mmap()`.

`change_protection()` chooses hugetlb or normal page-table traversal. The normal path walks from PGD down to PTE, preparing page-table levels as needed. Present PTEs are modified in batches when possible, with special handling to avoid unnecessary write faults only when COW, writenotify, soft-dirty, and userfaultfd constraints allow it. Non-present migration, device-private, and marker entries are updated by `change_softleaf_pte()`. TLB ranges are queued in the `mmu_gather` whenever a permission change requires flushing.

Protection-key allocation and freeing are small mmap-write-locked wrappers around `mm_pkey_alloc()`, `arch_set_user_pkey_access()`, and `mm_pkey_free()`.

## Dependencies

The file depends on page-table walking and locking, hugetlb, swap and migration entries, userfaultfd, KSM, LSM hooks, mempolicy, perf events, pkeys, architecture cache/TLB helpers, `mmu_gather`, VMA modification helpers, and local MM internals. It is sensitive to configuration such as `CONFIG_ARCH_HAS_PKEYS`, `CONFIG_NUMA_BALANCING`, hugetlb, transparent huge pages, userfaultfd write protection, and architecture PFN modification checks.

## Integration Points

The syscall layer is the user-visible protection-changing interface. Internal callers can use `change_protection()` for NUMA balancing, soft-dirty, or userfaultfd write-protect transitions. The code integrates with `mseal()` through `vma_is_sealed()`, with `mmu_gather.c` for deferred TLB flush/free semantics, with LSMs through `security_file_mprotect()`, with perf mmap notifications, and with architecture pkey and page-protection logic.

## Risks

- Permission changes must not grant access beyond `VM_MAYREAD`, `VM_MAYWRITE`, or `VM_MAYEXEC`.
- Sealed VMAs must reject protection changes; missing this check would undermine `mseal()`.
- Writable upgrades are safe only for dirty shared PTEs or exclusive anonymous private pages; otherwise the write-fault path must handle COW or writenotify.
- Large-folio batching must not assume all subpages have identical `PageAnonExclusive()` state.
- Non-present entries must preserve or clear soft-dirty and userfaultfd write-protect bits according to marker and migration semantics.
- TLB flush batching must cover every PTE where the effective hardware permission changed.
- `mmap_lock` is held for write, so hooks must avoid lock inversions and long blocking behavior.

## Test/Build Signals

Build signals include pkey-capable and non-pkey architectures, NUMA balancing, hugetlb, THP, userfaultfd, migration/device-private memory, PFNMAP/MIXEDMAP, and LSM-enabled builds. Runtime signals include `mprotect()` and `pkey_mprotect()` permission transitions, denial beyond `VM_MAY*`, sealed VMA rejection, correct COW behavior after private writable upgrades, userfaultfd write-protect resolution, NUMA PROT_NONE transitions, hugetlb protection changes, and no stale TLB or debug-VM warnings.
