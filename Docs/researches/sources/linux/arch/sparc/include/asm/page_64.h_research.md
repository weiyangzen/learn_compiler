# Research: sources/linux/arch/sparc/include/asm/page_64.h

## Purpose
Defines SPARC64 page operations, hugepage sizing, typed page-table wrappers, VA-hole exclusion policy, and kernel virtual/physical translation helpers.

## Important APIs/Data Structures
- Hugepage constants: `HPAGE_SHIFT`, `REAL_HPAGE_SHIFT`, large-page variants, `HUGE_MAX_HSTATE`, and related masks/orders.
- Page operations: `_clear_page`, `clear_user_page`, `copy_user_page`, `copy_user_highpage`, `copy_highpage`, optional `hugetlb_setup`.
- Strictly typed `pte_t`, `iopte_t`, `pmd_t`, `pud_t`, `pgd_t`, `pgprot_t`, and `pgtable_t`.
- VA-hole globals `sparc64_va_hole_top/bottom`, exclusion macros, `TASK_UNMAPPED_BASE`, `PAGE_OFFSET`, and translation helpers `__pa`, `__va`, `virt_to_page`, `virt_addr_valid`.

## Control Flow
Memory-management code uses these constants to choose hugepage geometry, enforce unmapped-base placement away from the VA hole, and translate between kernel VAs and physical addresses. Page copy/clear helpers back user memory operations.

## Dependencies
- Includes `<vdso/page.h>` and generic memory-model/getorder headers.
- Interacts with hugepage and transparent hugepage configuration.

## Integration Points
SPARC64 page tables, userspace VA layout, hugepage support, and highmem copy paths all depend on this file.

## Risks
VA-hole exclusion and hugepage geometry are policy-critical; mistakes can create unusable address-space layouts or wrong TLB assumptions. `PAGE_OFFSET` being variable rather than a constant also affects many consumers.

## Test/Build Signals
Build signal is successful SPARC64 MM compilation across hugepage configs. Runtime signals are correct user VA placement, page operations, and hugepage behavior.
