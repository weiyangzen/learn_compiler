# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp77.c

## Purpose
- Provides the MCP77 integrated-chipset display variant using G94-style DP/SOR state with older G84/NV50 channel and HDMI support.

## Important APIs/Data Structures
- Defines `mcp77_sor`, a SOR function table with G94 state/DP, NV50 power/clock/backlight, and G84 HDMI.
- Defines `mcp77_disp`, a display function table using NV50 oneinit/init/fini/intr/super and GT206/G82/GT200 class mappings.
- Exports `mcp77_disp_new()`.

## Control Flow
- `mcp77_sor_new()` creates a non-HDA SOR through `nvkm_ior_new_()`.
- `mcp77_disp_new()` delegates construction to `nvkm_disp_new_()` with the MCP77 display table.
- User channel creation uses mixed inherited descriptors: NV50 cursor/OIMM, G84 base, G94 core, and GT200 overlay.

## Dependencies
- Depends on G94 SOR/DP/core, G84 HDMI/base, GT200 overlay, NV50 display/head/DAC/PIOR helpers, and NVIF class IDs.

## Integration Points
- Selected for MCP77-family display devices.
- Common DP training reaches G94 callbacks through the MCP77 SOR table.
- Output initialization and connector grouping are inherited from `nv50_disp_oneinit()`.

## Risks
- Mixed class IDs and descriptors must match the integrated chipset's exposed EVO classes.
- Lack of HDA support in the SOR constructor affects output acquisition when audio is requested.

## Test/Build Signals
- Build verifies all reused G84/G94/GT200/NV50 symbols.
- Runtime signals include MCP77 display init, DP/HDMI modesets, and correct channel allocation under mixed class IDs.
