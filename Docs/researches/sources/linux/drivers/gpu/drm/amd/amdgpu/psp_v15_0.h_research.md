# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v15_0.h

## Purpose
`psp_v15_0.h` declares the PSP 15.0.0 callback installer.

## Important APIs/Data Structures
It includes `amdgpu_psp.h` and declares `void psp_v15_0_0_set_psp_funcs(struct psp_context *psp);`.

## Control Flow
There is no runtime logic.

## Dependencies
It depends on `struct psp_context` from `amdgpu_psp.h`.

## Integration Points
It binds PSP version-selection code to the implementation in `psp_v15_0.c`.

## Risks
The file name and include guard use v15.0.0 naming, so callers must distinguish it from other v15 variants such as 15.0.8.

## Test/Build Signals
Compile and link success for the setter are the primary signals.
