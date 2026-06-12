# Research: sources/linux/arch/arm64/mm/trans_pgd.c

## Purpose
This file builds transitional page tables for hibernate restore and kexec-like world switches. It copies selected portions of the current kernel page tables into separately allocated memory, can construct a one-page idmap for a transition target, and can duplicate the EL2 vector stub into safe memory.

## Important APIs/Data Structures
- `struct trans_pgd_info` is the caller-supplied context containing `trans_alloc_page` and its opaque argument.
- Allocation helper `trans_alloc()` wraps that callback.
- Hierarchical copy helpers: `copy_pte()`, `copy_pmd()`, `copy_pud()`, `copy_p4d()`, `copy_page_tables()`.
- Public APIs: `trans_pgd_create_copy()`, `trans_pgd_idmap_page()`, `trans_pgd_copy_el2_vectors()`.
- External vector blob: `trans_pgd_stub_vectors`.

## Control Flow
- `trans_pgd_create_copy()` allocates a destination PGD and copies the current kernel linear-map page tables for the requested virtual interval.
- Copying proceeds top-down, allocating destination tables on demand and rewriting copied leaf entries as kernel-valid writable mappings.
- `trans_pgd_idmap_page()` handles the special case of mapping one physical page through TTBR0 even when the address lies outside what normal populate helpers can encode; it constructs tables bottom-up and returns `trans_ttbr0` plus the required `t0sz`.
- `trans_pgd_copy_el2_vectors()` allocates a page, copies the assembly vector blob, and flushes PoU/PoC caches so the copied code is executable.

## Dependencies
- ARM64 page-table helpers and translation macros from `trans_pgd.h`, `pgalloc.h`, and `pgtable.h`.
- Generic MM, suspend, bug handling, and KFENCE headers.
- The assembly vector-table companion in `trans_pgd-asm.S`.

## Integration Points
- Used by hibernate and kexec transition code that cannot trust the current live page tables to remain intact while memory is being overwritten.
- Idmap generation is a bridge between normal C-managed page tables and low-level transition code that needs a minimal TTBR0 mapping.
- EL2 vector copying supports HVC-mediated restart and vector replacement during those transitions.

## Risks
- The copied tables are a writable projection of existing mappings, so callers must ensure the copied interval is narrow and appropriate for the transition.
- Allocation failure is surfaced as `-ENOMEM`; transition code must treat that as fatal because partial table construction is unusable.
- `trans_pgd_idmap_page()` assumes a one-off maximal-T0SZ bottom-up layout; changes to page-table geometry need careful review here.

## Test/Build Signals
- Runtime errors include an explicit `pr_err` on PGD allocation failure.
- Cache maintenance after copying EL2 vectors is a key correctness signal for executable code relocation.
- The file exports pure helper APIs rather than initcalls, so validation happens through hibernate/kexec paths.
