# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/mcp77.c

## Purpose
This file implements MCP77 integrated chipset clock handling for core, shader, host, and VDEC domains. It uses a mix of fixed references, PLLs, and dividers, with GT215 pre/post quiesce helpers.

## Important APIs/Data Structures
The exported constructor is `mcp77_clk_new`. `struct mcp77_clk` stores selected sources and pending control/coefficient/post-divider register values for core, shader, and VDEC. The callback table uses `mcp77_clk_read`, `mcp77_clk_calc`, `mcp77_clk_prog`, and `mcp77_clk_tidy`.

## Control Flow
Read paths decode master control register `0x00c054`, PLL control/coefficients, host muxes, and VDEC dividers. Calculation chooses between fixed HREF-derived clocks and PLL paths, preferring closest output and avoiding unnecessary PLL use. Programming pauses engines/FIFO, switches to safe clocks, programs PLL/divider registers, waits for PLL ready bits, switches master muxes, disables unused PLLs, then resumes.

## Dependencies
The file depends on BIOS PLL parsing, `nv04_pll_calc`, GT215 quiesce helpers, timer waits, and direct MMIO.

## Integration Points
It registers with the generic clock framework and exposes reclocking. It reuses GT215 FIFO-safe wrappers but owns MCP77-specific source planning and programming.

## Risks
Source enum debug messages mention `hclkm4` in places where VDEC/core semantics differ, so logs may not perfectly describe the selected source. PLL post-divider handling is chipset-specific and easy to regress with register changes.

## Test/Build Signals
Build requires GT215 helpers and NV04 PLL helper. Runtime checks should compare readback clocks for core/shader/VDEC, verify PLL ready wait success, and exercise transitions that both enable and disable core/shader PLLs.
