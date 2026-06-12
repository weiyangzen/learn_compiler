# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp89.c

## Purpose
- Provides the MCP89 integrated-chipset display variant with a custom DP lane map and GT215 HDMI/HDA/audio/backlight support.

## Important APIs/Data Structures
- Defines `mcp89_sor_dp` with lane order `{3,2,1,0}`, G94 link/power/pattern/drive/audio-symbol/active-symbol/watermark callbacks, and GT215 DP audio.
- Defines `mcp89_sor` with G94 state, NV50 power/clock, GT215 backlight/HDMI/HDA, and MCP89 DP callbacks.
- Exports `mcp89_disp_new()`.

## Control Flow
- `mcp89_sor_new()` creates an HDA-capable SOR.
- `mcp89_disp_new()` delegates to `nvkm_disp_new_()` with a GT214-class display function table using NV50 display infrastructure.
- Channel construction uses GT214 class IDs with inherited NV50/G84/G94 channel descriptors.

## Dependencies
- Depends on G94 DP/state/core helpers, GT215 HDMI/HDA/backlight/audio helpers, NV50 display resource helpers, and NVIF GT214 class IDs.

## Integration Points
- Common DP training uses the MCP89 lane map through `ior->func->dp->lanes`.
- HDMI/HDA audio paths use GT215 callbacks selected through the SOR table.
- Connector/output enumeration is inherited from `nv50_disp_oneinit()`.

## Risks
- The reversed DP lane map is the key hardware-specific detail; incorrect reuse would cause link training or signal integrity failures.
- HDA-capable SOR selection interacts with `outp.c` acquisition preference logic.

## Test/Build Signals
- Build verifies GT215/G94/NV50 helper linkage.
- Runtime signals include DP link training on MCP89 lane wiring, HDMI/DP audio, backlight behavior, and GT214 channel allocation.
