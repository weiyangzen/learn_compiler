# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm20b.c

## Purpose
Defines the GM20B/Tegra Maxwell VMM variant. It reuses GM200 descriptors and sparse support but switches aperture handling and page capability flags for integrated non-coherent memory behavior.

## Important APIs/Data Structures
Exports `gm20b_vmm_new` and `gm20b_vmm_new_fixed`. Static `gm20b_vmm_16` and `gm20b_vmm_17` function tables bind `gk20a_vmm_aper`, GF100 validation/flush, and GM200 descriptors.

## Control Flow
The variable constructor delegates to `gm200_vmm_new_` to honor explicit big-page args. The fixed constructor delegates to `gf100_vmm_new_` for FB-selected 16/17-bit layouts.

## Dependencies
Depends on GM200 descriptors/join, GK20A aperture handling, and GF100 VMM core helpers.

## Integration Points
Used by Tegra GM20B MMU setup and shares external constructor ABI with the rest of nouveau VMM implementations.

## Risks
The variant relies on inherited GF100 validation to interpret page flags and compression. Incorrect page capability flags could expose unsupported VRAM/coherent modes on Tegra.

## Test/Build Signals
Build needs GM200, GK20A, and GF100 symbols. Runtime signals include successful explicit/fixed constructor paths and only the expected Tegra page modes being advertised.
