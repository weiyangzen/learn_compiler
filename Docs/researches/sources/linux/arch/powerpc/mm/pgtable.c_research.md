# Research: sources/linux/arch/powerpc/mm/pgtable.c

## Purpose
- Holds shared PowerPC page-table manipulation code, including PTE filtering, access-flag promotion, hugepage PTE writes, kernel unmapping, and page-table walking helpers.
- Bridges generic MM expectations with PowerPC-specific execution-permission, cache-coherency, and hugepage semantics.

## Important APIs/Data Structures
- `set_ptes()` and `set_pte_at_unchecked()` store PTEs after passing them through `set_pte_filter()`.
- `ptep_set_access_flags()` and `huge_ptep_set_access_flags()` handle minor permission updates, especially recovering execute permission after I-cache coherency work.
- `unmap_kernel_page()`, `vmalloc_to_phys()`, and `__find_linux_pte()` are exported helpers used by other architecture and generic subsystems.
- `protection_map[]` provides the PowerPC VM flag to `pgprot_t` translation table.

## Control Flow
- The PTE filter path detects whether the page looks executable and normal, then either flushes I$/D$ coherency immediately or strips execute permission until an execution fault proves the page should become executable.
- Access-flag promotion rechecks whether an exec fault is being serviced and, on non-Book3S64 nohash setups, can clean the folio and restore `_PAGE_EXEC` before calling the low-level setter.
- Hugepage setters fan out a single logical huge mapping into one or more leaf entries, with a dedicated 8xx path for 8M folios and a generic leaf loop for other platforms.

## Dependencies
- Depends on folio/page helpers, page-table-check instrumentation, hugetlb helpers, TLB flush interfaces, and architecture-specific `__set_pte_at()` / `__ptep_set_access_flags()` backends.
- Uses MMU mode checks such as `radix_enabled()` and `mmu_has_feature(MMU_FTR_HPTE_TABLE)` to choose hash versus nohash behavior.

## Integration Points
- This file is central glue for page faults, `mprotect`, kernel mapping changes, vmalloc, and hugetlb code on PowerPC.
- The nohash TLB handlers and page-attribute code both depend on the PTE formats and exported helpers defined here.

## Risks
- Execute-permission filtering is subtle: it trades immediate executable mappings for lazy I-cache coherency and depends on fault context to restore `_PAGE_EXEC` correctly.
- The hugepage paths mix multiple architecture-specific leaf formats, so assumptions that hold on one PowerPC MMU family do not automatically hold on another.
- `__find_linux_pte()` intentionally races with THP split/collapse and only stays safe because of RCU/freeing rules and local copies of intermediate entries.

## Test/Build Signals
- Exports show this file is consumed broadly outside the local directory, especially `vmalloc_to_phys()` and `__find_linux_pte()`.
- Behavior changes with `CONFIG_PPC_BOOK3S`, `CONFIG_HUGETLB_PAGE`, `CONFIG_DEBUG_VM`, `CONFIG_PPC64`, and runtime radix/hash mode.
- There are no embedded tests; signals are stable page-fault handling, executable mapping correctness, and healthy hugetlb/vmalloc behavior.
