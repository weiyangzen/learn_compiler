# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/vmm.h

## Purpose
Defines r535 VASpace allocation and page-directory control payloads.

## Important APIs/data structures
`FERMI_VASPACE_A` and `NV_VASPACE_ALLOCATION_PARAMETERS` describe RM VASpace allocation. `NV90F1_CTRL_VASPACE_COPY_SERVER_RESERVED_PDES_PARAMS` copies server-reserved PDE levels. `NV0080_CTRL_DMA_SET_PAGE_DIRECTORY_PARAMS` and `NV0080_CTRL_DMA_UNSET_PAGE_DIRECTORY_PARAMS` attach or detach external page directories.

## Control flow
The header is declarative. VMM code allocates a VASpace, optionally reserves/copies the RM-managed VA range, or marks the VASpace externally owned and points RM at Nouveau's page directory.

## Dependencies
Depends on `nvrm/nvtypes.h` and call-site bitfield helpers. Page table shape comes from Nouveau VMM descriptors.

## Integration points
`r535/vmm.c` uses all major definitions here for `r535_mmu_vaspace_new()` and `r535_mmu_vaspace_del()`.

## Risks
The hard-coded split VAS range, page size, PDE level count, and aperture fields must match RM expectations. External page-directory ownership must be unset before freeing or RM may retain stale mappings.

## Test/build signals
Build signal is successful MMU/VMM adapter compilation. Runtime signals include successful VASpace promotion, page-directory controls, and clean VMM destruction without RM warnings.
