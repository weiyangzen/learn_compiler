# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pllnv04.c

## Purpose
This file implements the legacy NV04 PLL solver for single-stage and double-stage PLLs using BIOS-provided limits and chip-specific constraints.

## Important APIs/Data Structures
The exported API is `nv04_pll_calc`. Internal helpers `getMNP_single` and `getMNP_double` search M/N/P combinations. Inputs come from `struct nvbios_pll`, and outputs are N1/M1/N2/M2/P integers.

## Control Flow
For single-stage PLLs, the solver bounds VCO and input frequencies, iterates post-dividers and M values, rounds N, and tracks the closest result. For double-stage PLLs, it computes an output post-divider, iterates first-stage and second-stage values, applies fixed-gain and older-chip gain constraints, and tracks best output. The public function chooses the path based on `vco2.max_freq` and whether second-stage output pointers are present.

## Dependencies
Dependencies include BIOS version/chip metadata, BIOS PLL limits, NVKM logging, and integer math.

## Integration Points
Used by NV04/NV40/NV50/MCP77 clock and devinit programming code. It supplies the coefficient values but does not write hardware itself.

## Risks
Several chip-version heuristics are embedded in the solver, including maximum M clamps and second-stage gain restrictions. Some BIOSes may contain precomputed tables not used here. A zero return indicates no acceptable PLL and must be handled by callers.

## Test/Build Signals
Build coverage comes from legacy clock and devinit users. Runtime confidence comes from successful PLL programming on NV04 through NV50-era cards and no "unable to compute acceptable pll values" logs.
