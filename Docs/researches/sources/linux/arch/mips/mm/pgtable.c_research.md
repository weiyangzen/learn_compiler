# Research: sources/linux/arch/mips/mm/pgtable.c

## Purpose
Supplies the runtime allocator for a new MIPS PGD. It creates a fresh top-level page directory for an `mm_struct` and copies the kernel half from `init_mm`.

## Important APIs/data structures
- `pgd_alloc(struct mm_struct *mm)` is the only function in the file and is exported GPL-only.
- Uses `__pgd_alloc(mm, PGD_TABLE_ORDER)`, `pgd_init()`, `init_mm`, `USER_PTRS_PER_PGD`, and `PTRS_PER_PGD`.

## Control flow
`pgd_alloc()` allocates a raw PGD page set, initializes all entries to invalid-table defaults with `pgd_init()`, then copies only the kernel portion from the init task’s PGD so user entries remain empty while shared kernel mappings are preserved.

## Dependencies
Relies on generic MM definitions, `memcpy()`, and MIPS page-table allocation helpers from `asm/pgalloc.h`. Its correctness depends on the architecture-specific `pgd_init()` implementation selected by 32-bit or 64-bit builds.

## Integration points
This is called when new address spaces are created, so it sits on the fork/exec/mm creation path. It bridges early boot page-table templates with per-process PGD allocation.

## Risks
Copying the wrong PGD span would either leak user mappings or omit kernel mappings from new processes. The function assumes a strict split at `USER_PTRS_PER_PGD`.

## Test/build signals
`EXPORT_SYMBOL_GPL(pgd_alloc)` shows it is part of the architecture MM API. The file is tiny and has no local tests; practical coverage comes from process creation and context-switch workloads on MIPS kernels.
