# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/head.h

## Purpose
- Defines the NVKM display head abstraction, stored timing state, and generation-specific head operation contract.

## Important APIs/Data Structures
- `struct nvkm_head` stores the function table, owning display, head ID, list node, arm/asy `struct nvkm_head_state`, and NVKM object base.
- `struct nvkm_head_state` records horizontal/vertical totals, sync/blank boundaries, pixel clock, and output-resource depth.
- `struct nvkm_head_func` supplies `state`, `rgpos`, `rgclk`, `vblank_get`, and `vblank_put` callbacks.
- Declares generation constructors/counts for NV50, GF119, and GV100 heads.

## Control Flow
- No direct runtime flow; generation code fills `struct nvkm_head_func` tables and common helper code stores them in list-managed head objects.

## Dependencies
- Includes NVIF object declarations and `priv.h`.
- Logging macros depend on initialized display/subdev state.

## Integration Points
- Used by display init to enumerate heads, by supervisor code to program modesets per head, and by interrupt code for vblank.
- Output/resource state code reads head arm/asy timing and depth fields during modeset sequencing.

## Risks
- `struct nvkm_head_state` field meanings vary slightly by generation; older chips set some OR depth state from output resources instead of head registers.
- Callback availability differs by generation, so callers must respect function table capabilities.

## Test/Build Signals
- Compile coverage verifies generation head function signatures.
- Runtime signals include correct vblank enable/disable, raster position reads, mode-state inheritance, and supervisor head masks.
