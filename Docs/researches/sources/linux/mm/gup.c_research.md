# Research: sources/linux/mm/gup.c

## Purpose

`gup.c` implements the kernel get-user-pages and pin-user-pages machinery. It walks user page tables, faults pages in when requested, takes either ordinary references (`FOLL_GET`) or DMA-style pins (`FOLL_PIN`), releases pins with the matching unpin helpers, and handles special constraints for fast GUP, long-term pins, file-backed mappings, secret memory, huge pages, and memfd-backed folios.

## Important APIs/Data Structures

- Public GUP entry points: `get_user_pages()`, `get_user_pages_remote()`, `get_user_pages_unlocked()`, `get_user_pages_fast()`, and `get_user_pages_fast_only()`.
- Public PUP entry points: `pin_user_pages()`, `pin_user_pages_remote()`, `pin_user_pages_unlocked()`, and `pin_user_pages_fast()`.
- Release helpers: `unpin_user_page()`, `unpin_user_pages()`, `unpin_user_pages_dirty_lock()`, `unpin_user_page_range_dirty_lock()`, `unpin_user_folio()`, `unpin_folio()`, and `unpin_folios()`.
- Fault/prefault helpers: `fixup_user_fault()`, `populate_vma_page_range()`, `faultin_page_range()`, `__mm_populate()`, `fault_in_writeable()`, `fault_in_subpage_writeable()`, `fault_in_safe_writeable()`, `fault_in_readable()`, and `get_dump_page()` under `CONFIG_ELF_CORE`.
- Memfd folio APIs: `memfd_pin_folios()` and `folio_add_pins()`.
- Core internal structures and flags include `struct page`, `struct folio`, `struct vm_area_struct`, `struct mm_struct`, `FOLL_*` flags, `GUP_PIN_COUNTING_BIAS`, `MMF_HAS_PINNED`, and the migration helper wrapper `struct pages_or_folios`.

## Control Flow

Slow GUP starts in the exported wrappers, validates caller-visible flags with `is_valid_gup_args()`, and funnels into `__get_user_pages_locked()` or `__gup_longterm_locked()`. `__get_user_pages_locked()` manages `mmap_lock` acquisition and retry semantics, adds `FOLL_GET` for legacy callers that pass `pages`, sets `MMF_HAS_PINNED` for pin requests, and repeatedly calls `__get_user_pages()` while handling dropped locks and signal interruption.

`__get_user_pages()` un-tags the address, finds VMAs with `gup_vma_lookup()`, validates access with `check_vma_flags()`, and resolves each address through `follow_page_mask()`. The follow path descends through PGD/P4D/PUD/PMD/PTE helpers, supports huge PUD/PMD mappings, rejects or faults special cases, and uses `try_grab_folio()` to apply `FOLL_GET` or `FOLL_PIN` accounting. Missing or unshare-required pages go through `faultin_page()`, which translates GUP flags into `handle_mm_fault()` flags and reports retry, completed-fault, and error states back to the lock-management loop.

Fast GUP enters through `get_user_pages_fast*()` or `pin_user_pages_fast()`, validates flags, and calls `gup_fast_fallback()`. `gup_fast()` disables interrupts, walks page tables locklessly via `gup_fast_pgd_range()` down to PUD/PMD/PTE handlers, grabs folios with `try_grab_folio_fast()`, then validates that page-table entries did not change. If the fast walk pins fewer than requested and `FOLL_FAST_ONLY` is not set, `gup_fast_fallback()` completes the remainder with the slow locked path.

Long-term pins route through `__gup_longterm_locked()`, which wraps pinning in `memalloc_pin_save()` and then checks pinned pages with `check_and_migrate_movable_pages()`. When pages or folios are not long-term pinnable, the migration path isolates movable folios, converts device-coherent pins, unpins temporary references, migrates them, and returns `-EAGAIN` so the caller retries the entire pin.

Unpinning coalesces adjacent entries that belong to the same folio and calls `gup_put_folio()`, optionally marking folios dirty first. `gup_put_folio()` reverses the `FOLL_PIN` accounting: exact `_pincount` for large folios, biased normal refcount for small folios, and no pin count changes for zero folios.

`memfd_pin_folios()` validates that the file is shmem or hugetlb-backed, finds or allocates contiguous folios from the memfd page cache, pins them with `FOLL_PIN`, records the first-folio offset, and applies the same long-term migration screen used by page pins.

## Dependencies

This file depends on MM core types and helpers from `linux/mm.h`, page cache and folio helpers, rmap, swap entries, secretmem, hugetlb, migration, memremap, shmem, scheduler signal handling, architecture page-table and TLB helpers, and local MM internals from `internal.h` and `swap.h`. The fast path depends on architecture support through `CONFIG_HAVE_GUP_FAST`, atomic page-table reads, TLB table-free guarantees, and optional architecture hooks such as `gup_fast_permitted()`.

## Integration Points

The exported GUP and PUP APIs are used by direct I/O, RDMA, device drivers, ptrace-like accessors, futex fault fixups, core dumping, `mlock()` and `MAP_POPULATE` prefaulting, `madvise(MADV_POPULATE_*)`, and memfd consumers that need folio pins. `gup_test.c` in this work item exercises the exported APIs through debugfs ioctls. The implementation also integrates with memory migration, write-protect sequencing during fork, LRU draining, filesystem dirty tracking, secretmem rejection, hugetlb/THP page-table formats, and architecture cache/TLB maintenance.

## Risks

- Mixing `FOLL_GET` and `FOLL_PIN`, using `FOLL_LONGTERM` without a pin, or releasing pins with `put_page()` instead of `unpin_user_pages*()` corrupts the intended reference accounting.
- The fast path is intentionally conservative; missing a race check around page-table changes, THP split/collapse, fork write protection, or secret/file-backed filtering can create stale pins or COW violations.
- Long-term writable pins on dirty-tracked file mappings are rejected because they can bypass filesystem write-notify semantics.
- GUP results are snapshots: a returned page is kept alive, but the same virtual address can later map a different page.
- Error returns can be partial counts. Callers must release successfully returned pages when a later part of a request fails.
- `mmap_lock` can be dropped when `FOLL_UNLOCKABLE` is active, so callers that pass `locked` must honor the returned lock state.
- Debug and sanity checks focus on anonymous exclusive pages and DMA pin accounting; they can expose latent misuse in callers rather than failures local to this file.

## Test/Build Signals

Build signals include configurations with and without `CONFIG_MMU`, `CONFIG_HAVE_GUP_FAST`, `CONFIG_MIGRATION`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_PGTABLE_HAS_HUGE_LEAVES`, `CONFIG_HUGETLB_PAGE`, `CONFIG_ELF_CORE`, and `CONFIG_SECRETMEM`. Runtime signals include successful `gup_test` fast/basic/long-term ioctls, partial-pin handling, correct unpin dirtying, core-dump hole behavior for zero pages, `MADV_POPULATE_*` prefault behavior, THP and hugetlb coverage, rejection of secretmem and invalid long-term file-backed pins, and absence of `CONFIG_DEBUG_VM` warnings from pin sanity checks.
