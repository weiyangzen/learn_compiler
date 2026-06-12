# Research: sources/linux/mm/mapping_dirty_helpers.c

## Purpose

`mapping_dirty_helpers.c` provides helpers for write-protecting and cleaning PTEs that map a shared `address_space` range. It is designed for dirty tracking on shared writable mappings, especially cases where callers need to force future writes through faults and/or collect which page offsets were dirty before the clean operation.

## Important APIs And Data Structures

- `struct wp_walk` is the base page-walk state. It carries an `mmu_notifier_range`, the smallest and largest modified virtual addresses for efficient TLB flushing, and a total modified-PTE count.
- `struct clean_walk` extends `wp_walk` with an address-space bitmap base offset, a dirty bitmap, and the first/last dirty bitmap offsets touched.
- `wp_pte()` write-protects writable PTEs and records the virtual range that needs TLB flushing.
- `clean_record_pte()` clears dirty bits and records corresponding address-space page offsets in the caller's bitmap.
- `wp_clean_pmd_entry()` and `wp_clean_pud_entry()` intentionally avoid splitting transparent huge entries and warn if dirty/write huge entries are encountered.
- `wp_shared_mapping_range()` write-protects all applicable PTE mappings in a mapping range.
- `clean_record_shared_mapping_range()` cleans dirty PTEs in a mapping range and records dirty page offsets in a bitmap.

## Control Flow

Both exported helpers call `walk_page_mapping()` under `i_mmap_lock_read(mapping)`, which walks the VMAs mapping the target address-space page range. The walk is filtered by `wp_clean_test_walk()`, which skips VMAs that are not shared, may-write, non-hugetlb mappings.

Before each VMA walk, `wp_clean_pre_vma()` initializes an MMU notifier range with `MMU_NOTIFY_PROTECTION_PAGE`, starts notifier invalidation, flushes the cache range, initializes the modified-TLB range to empty, and increments pending TLB flush state. After the VMA walk, `wp_clean_post_vma()` flushes either the full notifier range for nested TLB flushes or just the touched subrange, ends the MMU notifier invalidation, and decrements pending flush state.

For write protection, `wp_pte()` reads each PTE and, if it is writable, performs a `ptep_modify_prot_start()` / `pte_wrprotect()` / `ptep_modify_prot_commit()` sequence, updates the modified count, and expands the TLB flush subrange.

For dirty recording, `clean_record_pte()` checks `pte_dirty()`, computes the address-space page offset from VMA start, VMA page offset, and `bitmap_pgoff`, clears the dirty bit through the same modify-protection sequence, marks the bitmap bit, updates the dirty bitmap `[start, end)` outputs, and expands the TLB flush subrange.

## Dependencies

The file depends on page-table walking over mappings, the address-space `i_mmap` interval tree lock, PTE/PMD/PUD dirty and write-protection helpers, MMU notifier ranges, cache and TLB flushing, hugetlb/THP identification, and bitmap operations. It includes `linux/pagewalk.h`, `linux/hugetlb.h`, `linux/bitops.h`, `linux/mmu_notifier.h`, `linux/mm_inline.h`, and architecture cache/TLB flush headers.

## Integration Points

- Filesystems, device drivers, or dirty-tracking subsystems can call `wp_shared_mapping_range()` to force future writes in a shared mapping to fault.
- Callers that maintain a page-offset dirty bitmap can call `clean_record_shared_mapping_range()` to atomically clear current dirty PTEs and learn which offsets were dirty.
- MMU notifier consumers such as secondary MMUs receive protection-change invalidation around the modified ranges.
- The helpers operate at the `address_space` level, so they affect all applicable VMAs mapping the specified file/page-cache range.

## Risks

- Transparent huge PMD/PUD entries are skipped rather than split. Dirty-tracking users must understand that huge entries are only warned about, not cleaned or write-protected here.
- The clean-and-record guarantee is intentionally weak for concurrent writers: dirty PTEs present at the start are recorded, but later writes may remain dirty, be recorded, or both.
- Bitmap sizing and `bitmap_pgoff` must match the walked address-space range. A caller-supplied bitmap that does not cover the computed offsets can be corrupted.
- MMU notifier and TLB flush ordering is central. Missing the pre/post callbacks or touched-range accounting can leave secondary MMUs or CPUs with stale writable/dirty translations.
- The VMA filter skips COW, read-only, and hugetlb VMAs. Callers expecting complete dirty tracking across those mappings need separate handling.

## Test And Build Signals

- Build signals include architecture THP PUD support (`CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`) and normal page-walk/MMU notifier availability.
- Functional tests should map the same file shared writable in one or more VMAs, dirty selected pages, call `clean_record_shared_mapping_range()`, and verify the bitmap, start/end offsets, and cleaned PTE state.
- Write-protect tests should call `wp_shared_mapping_range()`, verify the returned count excludes already read-only PTEs, and confirm later writes fault and redirty pages.
- Edge tests should cover partial ranges, multiple VMAs with different `vm_pgoff`, empty dirty sets, hugetlb VMAs being skipped, THP mappings not being split, and concurrent writers around the clean operation.
