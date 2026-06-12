# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/bar.h

## Purpose
Defines the r535 RPC payload for updating BAR1/BAR2 page-directory entries in GSP-RM.

## Important APIs/data structures
`NV_RPC_UPDATE_PDE_BAR_TYPE` identifies BAR1, BAR2, or invalid target. `UpdateBarPde_v15_00` carries the BAR selector, entry value, and entry-level shift. `rpc_update_bar_pde_v15_00` wraps that info for the RPC.

## Control flow
No executable logic is present. Callers prepare the wrapper and send the corresponding `UPDATE_BAR_PDE` RPC when BAR page-directory state changes.

## Dependencies
Depends on `nvrm/nvtypes.h` for alignment and scalar types. Constants align with the r535 RM ABI.

## Integration points
Integrates with BAR/VMM management that needs RM to mirror Nouveau page-directory updates. `gsp.c` reads `bar1PdeBase` and `bar2PdeBase` from static info, which are the companion BAR RM state used by BAR update paths.

## Risks
BAR selector or PDE shift mistakes can break BAR1/BAR2 GPU addressability. The enum is unversioned in this local header, so firmware/header mismatches are high impact.

## Test/build signals
Build validation is inclusion by BAR update helpers. Runtime signals include working BAR1/BAR2 mappings, successful VMM flushes, and absence of RM BAR update RPC failures.
