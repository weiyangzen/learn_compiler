# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp10b.c

## Purpose
Defines the GP10B/Tegra Pascal VMM variant. It reuses GP100 version-2 descriptors and fault methods with Tegra-specific aperture/page capability restrictions.

## Important APIs/Data Structures
Exports `gp10b_vmm_new`. Static `gp10b_vmm` binds `gp100_vmm_join`, `gk20a_vmm_aper`, `gp100_vmm_valid`, `gp100_vmm_flush`, `gp100_vmm_mthd`, and GP100 descriptor arrays.

## Control Flow
Construction delegates to `gp100_vmm_new_`, preserving fault replay argument parsing. Mapping, validation, and flushing are inherited from GP100 except aperture selection uses the Tegra helper.

## Dependencies
Depends on GP100 VMM descriptors/methods, GK20A aperture helper, and GF100 part handling.

## Integration Points
Used by the GP10B MMU path for integrated GPUs. It exposes the same public VMM constructor contract as discrete Pascal.

## Risks
Because most behavior is inherited, unsupported Tegra memory modes must be blocked by page flags and aperture selection. Fault replay methods may be present even where hardware/firmware support differs.

## Test/Build Signals
Build requires GP100 and GK20A symbols. Runtime signals include Tegra page capability exposure, non-coherent mappings, and constructor handling of replay-enabled and replay-disabled arguments.
