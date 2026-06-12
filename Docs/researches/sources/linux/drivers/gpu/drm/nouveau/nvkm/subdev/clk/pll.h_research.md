# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pll.h

## Purpose
This header declares shared PLL calculation helpers used by clock and devinit implementations across older and GT215+ hardware generations.

## Important APIs/Data Structures
It declares `nv04_pll_calc` for single/double-stage legacy PLLs and `gt215_pll_calc` for newer PLLs with optional fractional N support. It forward-declares `struct nvkm_subdev` and `struct nvbios_pll`.

## Control Flow
There is no direct control flow. Consumers parse BIOS PLL limits, then call these helpers to fill M/N/P/fN values before programming registers.

## Dependencies
The header includes `<core/os.h>` for core kernel/NVKM definitions and relies on BIOS PLL structures supplied by callers.

## Integration Points
Used by NV04, NV40, NV50, MCP77, GF100/GK104, GT215 clock files and multiple devinit PLL setters. It is the main shared boundary between BIOS PLL limits and generation-specific register programming.

## Risks
The two helpers use different argument conventions and return semantics. Callers must know whether fractional N is supported and whether zero means failure or exact-result absence.

## Test/Build Signals
Compile coverage from all PLL users is important. Runtime validation is successful PLL programming with frequencies close to requested BIOS/pstate targets.
