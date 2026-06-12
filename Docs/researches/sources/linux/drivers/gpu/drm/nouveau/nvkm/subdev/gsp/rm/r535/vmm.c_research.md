# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/vmm.c

## Purpose
Adapts Nouveau MMU/VMM objects to r535 GSP-RM VASpace objects and page-directory controls.

## Important APIs/data structures
Exports `r535_mmu_vaspace_new()`, `r535_mmu_vaspace_del()`, and `r535_mmu_new()`. Uses `NV_VASPACE_ALLOCATION_PARAMETERS`, `NV90F1_CTRL_VASPACE_COPY_SERVER_RESERVED_PDES_PARAMS`, and DMA set/unset page-directory params from `nvrm/vmm.h`.

## Control flow
`r535_mmu_new()` clones the hardware MMU function table and adds `promote_vmm`. `r535_mmu_vaspace_new()` creates a GSP client/device pair, allocates a FERMI VASpace, and either copies RM server-reserved PDEs for internally managed VASpaces or tells RM to use Nouveau's external root page directory. `r535_mmu_vaspace_del()` unsets external page directories, frees RM objects, destroys client/device state, and releases the reserved VMM range.

## Dependencies
Depends on Nouveau MMU/VMM structures, mutex-protected VMM allocation, page table descriptors, GSP RM client/device constructors, RM allocation/control helpers, and bitfield macros.

## Integration points
GR scrubber setup in `r570/gr.c` calls `r535_mmu_vaspace_new()` for a private scrubber VMM. Generic MMU promotion routes through `r535_mmu_promote_vmm()`.

## Risks
The code assumes a 512 MiB page shift and exact RM-managed VA start/size. PDE traversal assumes a specific `nvkm_vmm_page` descriptor chain. Error paths after partial construction rely on later cleanup by callers.

## Test/build signals
Build signal is successful MMU adapter compilation. Runtime signals include successful VMM promotion, external page-directory set/unset controls, and GR scrubber VASpace initialization.
