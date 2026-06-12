# Research: sources/linux/include/linux/page_table_check.h

## Purpose
Defines the public hooks used by memory-management code to validate page-table allocation, freeing, clearing, and entry installation when `CONFIG_PAGE_TABLE_CHECK` is enabled. When the feature is disabled, the same API compiles to no-op inline functions so callers can remain unconditional.

## Important APIs/Data Structures
The exported guarded functions are `page_table_check_alloc()`, `page_table_check_free()`, `page_table_check_pte_clear()`, `page_table_check_pmd_clear()`, `page_table_check_pud_clear()`, `page_table_check_ptes_set()`, `page_table_check_pmds_set()`, `page_table_check_puds_set()`, and `page_table_check_pte_clear_range()`. The enabled build declares backing `__page_table_check_*` implementations, `page_table_check_disabled` as a static key, and `page_table_check_ops` for page extension integration. Single-entry helper macros wrap the plural PMD/PUD setters.

## Control Flow
Each inline wrapper first tests `static_branch_likely(&page_table_check_disabled)`. If disabled at runtime, it returns immediately; otherwise it delegates to the corresponding implementation. The disabled compile-time branch provides empty wrappers with identical signatures.

## Dependencies
The enabled path depends on jump labels and kernel MM types such as `struct page`, `struct mm_struct`, `pte_t`, `pmd_t`, and `pud_t`, supplied by includers and MM headers.

## Integration Points
Callers in page-table allocation and mutation paths can invoke these hooks around allocator and PTE/PMD/PUD operations without carrying local `#ifdef` blocks. The `page_ext_operations` declaration ties the checker to page-extension metadata setup.

## Risks
The API relies on callers passing the exact entry value being cleared or installed and correct range counts. Incorrect call placement can either miss corruption or report false positives. Runtime gating by static key must match feature initialization state.

## Test/Build Signals
Compile coverage should include both `CONFIG_PAGE_TABLE_CHECK=y` and disabled builds to verify the declarations and no-op path. Runtime signals are page-table-check warnings or panics from the backing implementation when invalid mappings are detected.
