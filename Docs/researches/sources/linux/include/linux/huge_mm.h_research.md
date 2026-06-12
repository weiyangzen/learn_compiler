# Research: sources/linux/include/linux/huge_mm.h

## Purpose
This header defines the transparent huge page (THP) interface used by core memory management, page fault handling, migration, mremap, madvise, sysfs, and folio splitting code. It covers PMD-sized THP, optional PUD-sized THP, multi-size anonymous THP orders, file/DAX order masks, huge zero folios, and disabled-configuration stubs.

## Important APIs/Data Structures
Key fault and mapping APIs include `do_huge_pmd_anonymous_page()`, `do_huge_pmd_wp_page()`, `copy_huge_pmd()`, `zap_huge_pmd()`, `move_huge_pmd()`, `change_huge_pmd()`, and PFN/folio insertion helpers for PMD/PUD mappings. `enum transparent_hugepage_flag` drives global policy bits, while `enum tva_type` distinguishes smaps, page fault, khugepaged, and forced collapse checks. `struct thpsize` backs per-size sysfs objects. `enum mthp_stat_item` and `struct mthp_stat` define per-order multi-size THP statistics when sysfs THP support is built. Splitting APIs include `split_huge_page_to_order()`, `split_folio_to_order()`, `try_folio_split_to_order()`, deferred split helpers, and PMD/PUD split wrappers.

## Control Flow
Callers first filter candidate orders with `thp_vma_allowable_orders()`, which applies anonymous VMA sysfs/global policy and then delegates to `__thp_vma_allowable_orders()`. Address suitability is checked by `thp_vma_suitable_orders()`, which walks orders from highest to lowest and stops once alignment fits, because lower orders will also fit. PMD/PUD split macros re-read the entry and only call the heavy split implementation if the entry is huge. Lock helpers return the page table lock only when the current entry still represents a huge mapping.

## Dependencies
The header depends on `mm_types.h`, `fs.h`, `kobject.h`, page table architecture macros, `VM_*` flags, `MMF_*` mm flags, folio helpers, and optional config symbols such as `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SYSFS`, `CONFIG_MEMCG`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, and `CONFIG_PERSISTENT_HUGE_ZERO_FOLIO`.

## Integration Points
It integrates with page fault code, mmap address selection, madvise collapse/free paths, khugepaged, NUMA/device-private fault handlers, memcg deferred split queues, sysfs THP knobs, and zero-page users. DAX and file mappings use separate order masks from anonymous THP.

## Risks
The main risks are stale page-table classification without locks, order-mask mistakes that enable unsupported sizes, alignment errors for file-backed mappings, and stub behavior under disabled THP silently returning false or `-EINVAL`. Huge zero folio access uses `READ_ONCE()` but still requires lifetime discipline outside this header.

## Test/Build Signals
Build coverage should include THP enabled and disabled, PUD THP enabled and disabled, sysfs enabled and disabled, and memcg enabled. Runtime signals include THP fault allocation/fallback counters, split success/failure counters, `madvise(MADV_COLLAPSE)` behavior, smaps `THPeligible`, huge zero page use, and page-table lock assertions around PMD/PUD split and zap paths.
