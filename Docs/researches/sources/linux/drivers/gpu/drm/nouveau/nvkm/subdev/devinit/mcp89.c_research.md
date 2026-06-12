# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/mcp89.c

## Purpose
This file defines MCP89 devinit using NV50 common init/post behavior, GT215 PLL programming, and MCP89-specific engine disable masks.

## Important APIs/Data Structures
The exported constructor is `mcp89_devinit_new`. The static function table delegates to `nv50_devinit_preinit`, `nv50_devinit_init`, `nv04_devinit_post`, `gt215_devinit_pll_set`, and `mcp89_devinit_disable`.

## Control Flow
Disable reads `0x001540` and `0x00154c` to disable MSPDEC, MSPPP, DISP, MSVLD, VIC, and CE as appropriate.

## Dependencies
Depends on NV50 devinit helpers, GT215 PLL setter, BIOS init support, and direct MMIO.

## Integration Points
The constructor uses `nv50_devinit_new_`, so MCP89 participates in generic NV50-style devinit lifecycle while customizing only disable and PLL behavior.

## Risks
Engine availability bit mapping is MCP89-specific. Wrong mapping affects video/copy/display engine registration or power state.

## Test/Build Signals
Build requires GT215 PLL setter declaration. Runtime checks should verify media/VIC/CE engines are disabled only when corresponding hardware bits say so.
