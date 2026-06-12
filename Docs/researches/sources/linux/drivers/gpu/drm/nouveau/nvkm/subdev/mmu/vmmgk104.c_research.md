# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk104.c

## Purpose
Specializes the GF100 VMM backend for GK104-class Kepler GPUs. Its main difference is LPT invalidation behavior for big-page descriptors while otherwise reusing GF100 mapping, validation, join, and flush logic.

## Important APIs/Data Structures
Exports `gk104_vmm_lpt_invalid`, four descriptor arrays for 16/17-bit big-page combinations, and `gk104_vmm_new`. Static `gk104_vmm_16` and `gk104_vmm_17` function tables bind GF100 callbacks to GK104 descriptors.

## Control Flow
Invalidation fills LPT entries with `VALID_FALSE + PRIV` so hardware ignores corresponding small PTEs. Construction calls `gf100_vmm_new_`, which selects 16-bit or 17-bit big-page tables from the FB page configuration.

## Dependencies
Depends on `vmm.h` and exported GF100 helpers: PGT operations, PGD PDE writes, aperture validation, invalidation, join, and part handling.

## Integration Points
Provides descriptor arrays that are reused by Tegra GK20A variants. It plugs into the MMU generation table through `gk104_vmm_new`.

## Risks
The file assumes GF100 encodings are valid except for LPT invalid entries. A wrong invalid bit pattern can make stale small pages visible below large-page mappings.

## Test/Build Signals
Build succeeds only when GF100 symbols are linked. Runtime signals are correct 16/17-bit constructor selection, big-page invalidation behavior, and absence of stale translations after remapping.
