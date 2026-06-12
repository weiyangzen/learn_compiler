# Research: sources/linux/arch/arm/mm/pgd.c

## Purpose
Allocates and frees ARM top-level page-directory structures while preserving required kernel mappings, low-vector mappings, and ARM LPAE-specific module/pkmap tables.

## Important APIs/Data Structures
- `pgd_alloc(struct mm_struct *mm)` and `pgd_free(struct mm_struct *mm, pgd_t *pgd_base)`.
- `_pgd_alloc/_pgd_free`: implementation switches between classic ARM and LPAE allocation styles.
- Standard page-table layers `pgd_t`, `p4d_t`, `pud_t`, `pmd_t`, `pte_t`.

## Control Flow
- `pgd_alloc()` allocates a new top-level directory, copies kernel-half entries from `swapper_pg_dir`, and cleans the D-cache for the copied PGD.
- Under `CONFIG_ARM_LPAE`, it additionally allocates module/pkmap tables and copies KASAN PMD mappings when configured.
- When vectors are low, it allocates the first-page tables explicitly, copies the first two vector PTEs from the kernel page tables, and fixes the vectors domain on non-LPAE builds.
- `pgd_free()` walks the same structure in reverse order, freeing the low-vector tables first and then any extra LPAE per-PGD tables.

## Dependencies
- Generic MM allocation/free helpers and ARM page-table utilities from `<asm/pgalloc.h>`.
- ARM cache maintenance via `clean_dcache_area()` because page tables must be visible to hardware page-table walkers.
- Local constants from `mm.h`, plus vector placement from `vectors_high()`.

## Integration Points
- Central to process address-space creation and teardown in ARM `fork()`/`mm` lifecycle paths.
- Must match the expectations of `cpu_*_switch_mm` and `cpu_*_set_pte_ext` implementations in the processor assembly files.
- Special-cases `MODULES_VADDR`, `TASK_SIZE`, and KASAN shadow mappings, so it ties directly into module loading and sanitizers.

## Risks
- Allocation unwinding is multi-stage and architecture-dependent; missing one decrement or free would leak page tables or mm counters.
- Low-vector handling is subtle on non-LPAE kernels because the vectors domain must be preserved explicitly.
- The LPAE free path skips `L_PGD_SWAPPER` entries, so incorrect tagging would either leak or double-free shared kernel tables.

## Test/Build Signals
- Build behavior changes under `CONFIG_ARM_LPAE` and `CONFIG_KASAN`.
- There are no direct unit tests here; process creation, module mappings, and low-vector exception handling are the practical signals.
