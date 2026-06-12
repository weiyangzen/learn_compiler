# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgv100.c

## Purpose
Implements the GV100 Volta VMM variant. It mostly reuses GP100 version-2 page-table behavior but customizes instance-memory join data for Volta's multi-entry PDB layout.

## Important APIs/Data Structures
Exports `gv100_vmm_join` and `gv100_vmm_new`. Static `gv100_vmm` binds GP100 validation, methods, flush, invalidate, and descriptors with `gv100_vmm_join`.

## Control Flow
`gv100_vmm_join` first calls `gp100_vmm_join`, reads the PDB data from instance memory, clears a field at `0x21c`, then initializes 64 PDB slots from `0x2a0` onward according to a mask currently containing bit 0. Constructor delegates to `gp100_vmm_new_`.

## Dependencies
Depends on GP100 VMM helpers, GF100 part/aperture handling, FB/LTC headers, and NVIF GP100 argument definitions.

## Integration Points
Base join behavior is reused by TU102 and GH100 VMM function tables. The instance-memory layout is consumed by channel/BAR context setup.

## Risks
The slot initialization loop is tightly coupled to hardware instance-memory format. A wrong mask or offset could invalidate all address spaces except the first.

## Test/Build Signals
Build requires GP100 symbols. Runtime signals include successful channel context creation, no fault replay regressions, and valid mappings across all advertised page sizes.
