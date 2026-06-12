# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/pllgt215.c

## Purpose
This file implements the GT215-style PLL solver, including optional fractional-N calculation.

## Important APIs/Data Structures
The exported API is `gt215_pll_calc(struct nvkm_subdev *, struct nvbios_pll *, u32 freq, int *N, int *fN, int *M, int *P)`. It consumes BIOS PLL limits and writes selected P/N/fN/M outputs.

## Control Flow
The solver chooses a post-divider from VCO max and min/max P limits, computes a valid M range from reference input limits, iterates M values, derives N and optional fractional remainder, checks N limits, and tracks best integer error. If `pfN` is provided, it returns after computing fractional-N fields.

## Dependencies
Dependencies are BIOS PLL limit data, NVKM error logging, integer math, and `pll.h`.

## Integration Points
Used by GT215/GF100/GK104 clock calculation and by GT215/GF100/GV100/TU102/GA100 devinit VPLL programming paths.

## Risks
The fractional-N path returns early rather than searching all M choices, relying on the current M as suitable. Integer mode reports `-EINVAL` only when no candidate exists, so callers must compare returned frequency to target if precision matters.

## Test/Build Signals
Build confirms prototypes line up. Runtime signals are absence of "unable to find matching pll values" and display/engine PLL registers programming to stable frequencies.
