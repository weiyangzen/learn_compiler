# Research: sources/linux/mm/userfaultfd.c

## Purpose

`userfaultfd.c` implements memory-management helpers behind userfaultfd operations. It handles atomic page fills for missing faults, zeropage insertion, continuation of existing page-cache pages, poison markers, write-protect operations, zero-copy page moves, VMA capability checks, range registration, and release-time cleanup of userfaultfd state.

## Important APIs/Data Structures

- `struct mfill_state` carries userfaultfd fill state: context, source/destination ranges, current VMA, current addresses, flags, and destination PMD.
- `struct vm_uffd_ops` is consumed through `vma_uffd_ops()` to abstract anonymous versus file-backed userfaultfd operations.
- Public fill entry points are `mfill_atomic_copy()`, `mfill_atomic_zeropage()`, `mfill_atomic_continue()`, and `mfill_atomic_poison()`.
- Write-protect entry points are `uffd_wp_range()` and `mwriteprotect_range()`.
- Move support is exposed through `move_pages()`, with lower-level helpers for present PTEs, swap PTEs, zeropage PTEs, and huge PMDs.
- Registration and teardown APIs include `vma_can_userfault()`, `userfaultfd_register_range()`, `userfaultfd_clear_vma()`, `userfaultfd_reset_ctx()`, `userfaultfd_release_new()`, and `userfaultfd_release_all()`.

## Control Flow

Atomic fill operations enter through one of the `mfill_atomic_*()` wrappers, which set a mode in `uffd_flags_t` and call `mfill_atomic()`. That function validates page alignment assumptions, locks and validates the destination VMA through `mfill_get_vma()`, and either delegates to the hugetlb path or iterates page by page. Each page establishes a destination PMD and dispatches to `mfill_atomic_pte()`, which chooses copy, zeropage, continue, or poison behavior.

For anonymous copy and zeropage fills, `__mfill_atomic_pte()` allocates or prepares a folio, optionally copies userspace data, marks the folio uptodate, inserts it into page cache when required by the VMA ops, and installs the PTE. Copying may temporarily drop VMA locks via `mfill_copy_folio_retry()` to avoid mmap-lock recursion deadlocks. `mfill_atomic_pte_continue()` locates an existing page-cache folio without allocation and maps it. `mfill_atomic_pte_poison()` installs a poisoned PTE marker without overwriting any existing entry.

Write protection uses `mwriteprotect_range()` to lock the mm, reject concurrent map changes, iterate VMAs, check that each VMA has userfaultfd write-protect state, and call `uffd_wp_range()`. That routine invokes `change_protection()` with UFFD write-protect or resolve flags and may request writable upgrades when the VMA wants manual PTE write upgrades.

Page movement enters through `move_pages()`. It locks source and destination VMAs, verifies map stability through `map_changing_lock`, checks that ranges are in compatible anonymous writable non-shared VMAs, then walks PMD/PTE ranges. Huge PMDs may be moved directly or split. PTE paths move present anonymous folios, swap entries, or zeropages under ordered page-table locks, with mmu notifier invalidation around the operation.

Registration uses `userfaultfd_register_range()` to iterate a range, validate each VMA with `vma_can_userfault()`, split or merge using `vma_modify_flags_uffd()`, set the context, and handle hugetlb PMD sharing restrictions. Release paths iterate VMAs and reset or clear contexts.

## Dependencies

This file depends on MM core, rmap, swap, page-table, hugetlb, mmu notifier, VMA iterator, and userfaultfd kernel interfaces. It includes local `"internal.h"` and `"swap.h"`. Conditional paths depend on `CONFIG_PER_VMA_LOCK`, `CONFIG_HUGETLB_PAGE`, and `CONFIG_TRANSPARENT_HUGEPAGE`.

## Integration Points

The file is a bridge between userfaultfd ioctl-level commands and low-level memory-management mechanisms. It integrates with VMA locking, mmap locks, `map_changing_lock`, anon-vma preparation, file/shmem userfaultfd ops, folio allocation and rmap accounting, hugetlb fault serialization, mmu notifier invalidation, page-table locking, VMA flag modification in `vma.c`, and release-time mm teardown.

## Risks

The main risks are concurrency and partial progress. Map changes can race with fills and moves, so many paths return `-EAGAIN` for userspace retry. Page-table state may change between lockless reads and locked updates. Copying from userspace under mmap lock can deadlock, requiring retry logic with locks dropped. Huge-page, swap-cache, poisoned, and DMA-pinned folio cases have strict rejection paths. Many operations return short byte counts, so callers must handle partial completion carefully.

## Test/Build Signals

Build coverage should include configurations with and without per-VMA locks, hugetlb, transparent huge pages, PTE markers, and UFFD write-protect support. Runtime signals include `VM_WARN_ON_ONCE()` checks for invalid alignment, impossible states, unknown modes, VMA boundary violations, and unsupported operations. Useful tests cover UFFDIO_COPY, ZEROPAGE, CONTINUE, POISON, WRITEPROTECT, MOVE with and without source holes, hugetlb alignment failures, MAP_PRIVATE file holes, concurrent `mremap()` returning `-EAGAIN`, and release cleanup of registered VMAs.
