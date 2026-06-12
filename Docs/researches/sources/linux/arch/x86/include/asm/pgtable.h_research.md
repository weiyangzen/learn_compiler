# Research: sources/linux/arch/x86/include/asm/pgtable.h

## Purpose
Acts as the main x86 page-table semantics header, tying together architecture-specific entry formats, access-bit manipulation, shadow-stack handling, PKRU checks, PTI helpers, safe setters, and the generic MM hooks expected by Linux.

## Important APIs/Data Structures
- The early section wires native vs paravirt implementations of `set_pte/pmd/pud/p4d/pgd`, `pte_val()`, and friends, then builds flag-manipulation helpers like `pte_dirty()`, `pte_write()`, `pte_exec()`, `pmd_leaf()`, and hugepage predicates on top of those accessors.
- Entry-construction and mutation helpers (`pfn_pte()`, `pte_modify()`, `pmd_modify()`, `pgprot_modify()`, `pte_wrprotect()`, `pte_mkwrite()`, `pte_mkdirty()`, and the PMD/PUD equivalents) encode the subtle x86 rules for PROT_NONE inversion, PAT preservation, and shadow-stack `Write=0,Dirty=1` avoidance.
- The middle section defines presence/none/bad predicates, `*_page_vaddr()` lookups, page-table establishment helpers, PTI pointer-flipping helpers, and `clone_pgd_range()` for top-level table duplication.
- Later helpers add swap-entry metadata (`pte_swp_*`, `pmd_swp_*`), PKRU permission checks (`pte_flags_pkey()`, `__pte_access_permitted()`), page-table-check integration, Xen/non-Xen feature quirks, and `set_p*_safe()` wrappers that document when TLB flush elision is legal.
- The header also exports major arch hooks like `ptep_set_access_flags()`, `pmdp_invalidate_ad()`, `arch_check_zapped_*()`, `arch_memory_failure()`, and `populate_extra_pte/pmd()`.

## Control Flow
This header contains real executable policy. Presence and bad-entry predicates steer generic MM behavior; entry mutation helpers carefully preserve or shift dirty/accessed bits to avoid accidental shadow-stack encodings; PTI helpers flip a fixed pointer bit to move between kernel and user top-level tables; permission checks combine `_PAGE_*` bits with live PKRU state. Many of the helpers are tiny, but together they define how x86 page-table state evolves at runtime.

## Dependencies
- Includes: `<linux/mem_encrypt.h>`, `<asm/page.h>`, `<asm/pgtable_types.h>`, `<linux/spinlock.h>`, `<asm/x86_init.h>`, `<asm/pkru.h>`, `<asm/fpu/api.h>`, `<asm/coco.h>`, `<asm-generic/pgtable_uffd.h>`, `<linux/page_table_check.h>`, ....
- Configuration gates visible in this header: `CONFIG_DEBUG_WX`, `CONFIG_PARAVIRT_XXL`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_ARCH_SUPPORTS_PMD_PFNMAP`, `CONFIG_ARCH_SUPPORTS_PUD_PFNMAP`, `CONFIG_HAVE_ARCH_USERFAULTFD_WP`, `CONFIG_HAVE_ARCH_SOFT_DIRTY`, `CONFIG_DEBUG_VM`, `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`, ....
- Externally supplied state or entry points referenced directly: `extern pgd_t early_top_pgt[PTRS_PER_PGD]`, `extern spinlock_t pgd_lock`, `extern struct list_head pgd_list`, `extern struct mm_struct *pgd_page_get_mm(struct page *page)`, `extern pmdval_t early_pmd_flags`, `extern int direct_gbpages`.
- Named types declared locally include `struct seq_file`, `struct vm_area_struct`, `enum page_cache_mode`, `enum page_cache_mode`, `struct vm_area_struct`, `struct vm_area_struct`.
- Callable surface visible from this header includes `__early_make_pgtable`, `ptdump_walk_pgd_level`, `ptdump_walk_pgd_level_checkwx`, `ptdump_walk_user_pgd_level_checkwx`, `native_make_pmd`, `native_make_pmd`, `native_make_pud`, `native_make_pud`, `cc_mkdec`, `return`, ....

## Integration Points
- Sits at the center of x86 MM and is consumed by fault handling, mprotect, THP, swap, userfaultfd, page-table check, PTI, paravirt, and PKRU-aware access validation.
- Pulls in architecture modules such as `pkru.h`, `coco.h`, `x86_init.h`, page-table check support, and the architecture-specific 32-bit or 64-bit leaf headers.

## Risks
- This file is one of the highest-risk headers in arch/x86: a small change can alter page-table encoding, TLB-flush requirements, shadow-stack behavior, or PKRU permission enforcement.
- The shadow-stack saved-dirty logic is particularly fragile because it intentionally separates software dirty tracking from hardware dirty semantics depending on the write bit.
- PTI pointer switching and safe-set helpers encode invariants that other code assumes; breaking them can corrupt top-level table pairing or skip a required TLB flush.

## Test/Build Signals
- Coverage should include 32-bit, 64-bit, PAE, PTI, paravirt, THP, userfaultfd write-protect, page-table-check, PKRU, and shadow-stack capable builds.
- Runtime signals are page faults, permission anomalies, wrong hugepage behavior, or security-sensitive regressions rather than obvious compile-time failures.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.
