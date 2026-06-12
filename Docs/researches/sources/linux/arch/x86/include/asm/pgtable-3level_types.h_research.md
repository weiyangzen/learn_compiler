# Research: sources/linux/arch/x86/include/asm/pgtable-3level_types.h

## Purpose
Defines the PAE x86 type layout and tree geometry for three-level paging on 32-bit kernels.

## Important APIs/Data Structures
- `pte_t` and `pmd_t` are split unions exposing low/high 32-bit halves plus a full 64-bit value, which matches how PAE hardware and update helpers operate.
- `PGDIR_SHIFT`, `PMD_SHIFT`, `PTRS_PER_PGD`, `PTRS_PER_PMD`, and `PTRS_PER_PTE` describe the 4-entry PGD / 512-entry PMD/PTE shape of PAE.
- `MAX_POSSIBLE_PHYSMEM_BITS` documents the 36-bit physical-address ceiling assumed for this mode.

## Control Flow
Declarative only. The main job is to tell the rest of MM that entries are 64-bit wide even though the kernel is 32-bit, and that the tree shape differs from classic i386.

## Dependencies
- Includes: `<linux/types.h>`.
- Configuration gates visible in this header: `CONFIG_PAGE_OFFSET`.
- Named types declared locally include `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`, `pgdval_t`, `pgprotval_t`.

## Integration Points
- Chosen by `pgtable_32_types.h` for `CONFIG_X86_PAE`, then consumed by PAE-specific setters and the common pgtable helpers.

## Risks
- Because update code relies on the split low/high view, any type-layout drift here would immediately desynchronize the helper logic in `pgtable-3level.h`.

## Test/Build Signals
- Compile-time PAE coverage is the essential validation signal.
