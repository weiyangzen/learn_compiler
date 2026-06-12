# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk20a.c

## Purpose
Defines the GK20A/Tegra Kepler VMM variant. It narrows supported apertures/page flags for integrated non-coherent memory use while reusing GK104/GF100 descriptors and operations.

## Important APIs/Data Structures
Exports `gk20a_vmm_aper` and `gk20a_vmm_new`. Static `gk20a_vmm_16` and `gk20a_vmm_17` function tables select GK104 descriptor arrays with Tegra-specific page capability flags.

## Control Flow
`gk20a_vmm_aper` accepts only `NVKM_MEM_TARGET_NCOH`. Constructors delegate to `gf100_vmm_new_`, which chooses 16-bit or 17-bit big-page layout based on FB configuration.

## Dependencies
Depends on GF100 VMM helpers, GK104 descriptor arrays, and core memory target definitions. It includes `core/memory.h` for memory target constants.

## Integration Points
Used by Tegra GPU MMU setup where system memory is the primary target. The public constructor matches the common nouveau VMM creation signature.

## Risks
The static function tables assign `.aper = gf100_vmm_aper` despite defining `gk20a_vmm_aper`; if intentional compatibility is not guaranteed, aperture acceptance may be broader than expected by the purpose of the file. Page flags restrict visible capabilities but do not replace aperture validation.

## Test/Build Signals
Build needs GK104 and GF100 VMM symbols. Runtime checks should include mapping NCOH memory, rejecting unsupported targets when the intended aperture helper is active, and validating Tegra page flag exposure.
