# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmtu102.c

## Purpose
Defines the TU102/Turing VMM variant. It reuses GP100/GV100 page-table behavior but provides a newer flush path using Turing MMU registers and optional RM BAR2 PDB state.

## Important APIs/Data Structures
Exports `tu102_vmm_flush` and `tu102_vmm_new`. Static `tu102_vmm` binds `gv100_vmm_join`, GF100 part/aperture, GP100 validation/methods/descriptors, and the TU102 flush callback.

## Control Flow
Flush builds a PAGE_ALL command, adds HUB_ONLY/ALL_PDB bits when BAR has references, locks the MMU mutex, writes the PDB base from `vmm->pd` or `vmm->rm.bar2_pdb`, submits the invalidate command at `0xb830b0`, and polls until the busy bit clears.

## Dependencies
Depends on GP100 descriptors/methods/constructor, GV100 join, GF100 helpers, timer polling, and shared VMM state for RM BAR2 PDB.

## Integration Points
Used by Turing MMU construction and as the flush implementation for GH100 function table reuse. Exposes the common constructor via `gp100_vmm_new_`.

## Risks
Wrong PDB source can flush the wrong address space. The BAR reference path uses an explicit hack bit combination and should be regression-tested around BAR mappings.

## Test/Build Signals
Build requires GP100 and GV100 VMM objects. Runtime signals include flush completion on `0xb830b0`, BAR2 mapping operations, and fault replay method behavior inherited from GP100.
