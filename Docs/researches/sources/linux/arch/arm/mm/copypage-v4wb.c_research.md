# Research: sources/linux/arch/arm/mm/copypage-v4wb.c

## Purpose
- Supplies ARMv4 write-back cache specific user-page copy and clear wrappers and registers them in the `cpu_user_fns` table.

## Important APIs/Data Structures
- `v4wb_copy_user_page` low-level backend symbol.
- `v4wb_copy_user_highpage`, `v4wb_clear_user_highpage`.
- `struct cpu_user_fns v4wb_user_fns`.

## Control Flow
- The wrappers kmap the relevant page(s), invoke the CPU-specific copy/clear helper, and unmap the temporary kernel mappings.
- The code is thin; the interesting cache behavior lives in the backend copy primitive selected for the v4 write-back core.

## Dependencies
- Uses `linux/highmem.h` and the architecture `cpu_user_fns` contract.
- Depends on external low-level v4wb page-copy assembly/helpers.

## Integration Points
- Installed as the user-page helper backend on ARMv4 write-back cache systems.
- Participates in high-frequency page fault and zero-page population paths.

## Risks
- Although simple, these wrappers still need exact mapping/unmapping ordering or they can leak atomic kmaps or misuse highmem pages.
- Any mismatch between wrapper expectations and backend helper semantics breaks page population globally on the selected CPU family.

## Test/Build Signals
- Compile selection follows the ARMv4WB CPU support path.
- Runtime regressions appear as bad page contents or coherency issues during user-page instantiation.
