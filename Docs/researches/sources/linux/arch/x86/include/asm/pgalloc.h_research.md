# Research: sources/linux/arch/x86/include/asm/pgalloc.h

## Purpose
Defines x86 page-table allocation and population helpers, including paravirt hooks and PTI-aware PGD sizing decisions.

## Important APIs/Data Structures
- `pgd_allocation_order()` is the key policy helper: when PTI is active it returns order-1 so kernel/user top-level tables can occupy the two 4K halves of one 8K allocation.
- `paravirt_pgd_alloc/free()` and the `paravirt_alloc_*`/`paravirt_release_*` hooks are either routed to paravirt code or compiled into no-ops.
- `pmd_populate*()`, `pud_populate*()`, `p4d_populate*()`, and `pgd_populate*()` wire freshly allocated lower-level tables into their parent entries and notify paravirt backends of the PFN attachment.
- The `__*free_tlb()` wrappers show where page-table page release plugs into `mmu_gather`-based teardown.

## Control Flow
Allocation order is selected by a single runtime CPU-feature predicate for PTI. Population helpers then follow the page-table depth configured for the build, optionally short-circuiting when 5-level paging is disabled, and call the matching paravirt notifier before writing the parent entry.

## Dependencies
- Includes: `<linux/threads.h>`, `<linux/mm.h>		/* for struct page */`, `<linux/pagemap.h>`, `<asm/cpufeature.h>`, `<asm-generic/pgalloc.h>`, `<asm/paravirt.h>`.
- Configuration gates visible in this header: `CONFIG_PARAVIRT_XXL`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_X86_PAE`.
- Externally supplied state or entry points referenced directly: `extern pgd_t *pgd_alloc(struct mm_struct *)`, `extern void pgd_free(struct mm_struct *mm, pgd_t *pgd)`, `extern pgtable_t pte_alloc_one(struct mm_struct *)`, `extern void ___pte_free_tlb(struct mmu_gather *tlb, struct page *pte)`, `extern void ___pmd_free_tlb(struct mmu_gather *tlb, pmd_t *pmd)`, `extern void pud_populate(struct mm_struct *mm, pud_t *pudp, pmd_t *pmd)`.
- Named types declared locally include `struct page`.
- Callable surface visible from this header includes `pgd_free`, `pte_alloc_one`, `___pte_free_tlb`, `___pte_free_tlb`, `paravirt_alloc_pte`, `set_pmd`, `paravirt_alloc_pte`, `set_pmd_safe`, `paravirt_alloc_pte`, `set_pmd`, ....

## Integration Points
- Bridges generic pgalloc interfaces to x86 page-table shape and to paravirtual MMU backends.
- Used during both page-table creation and teardown paths in the core MM.

## Risks
- The PTI order-1 contract is subtle but critical; getting it wrong breaks the bit-flip convention used to switch between kernel and user PGDs.
- Population helpers must keep paravirt notifications and actual entry installation consistent, or guests can observe incomplete page-table state.

## Test/Build Signals
- Coverage should include PTI, paravirt XXL, PAE, and LA57-capable builds.
- Runtime failures typically surface as page faults during page-table creation or teardown, especially under hypervisors or PTI.
