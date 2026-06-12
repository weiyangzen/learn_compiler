# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v12_0.h

## Purpose
`psp_v12_0.h` exposes the PSP v12 callback installer.

## Important APIs/Data Structures
It declares `void psp_v12_0_set_psp_funcs(struct psp_context *psp);` after including `amdgpu_psp.h`.

## Control Flow
No runtime control flow exists in the header.

## Dependencies
The dependency is `amdgpu_psp.h` for `struct psp_context`.

## Integration Points
Version selection code includes this file to bind PSP v12 behavior implemented in `psp_v12_0.c`.

## Risks
The declaration does not express which callback slots v12 supports; any assumptions must be kept aligned with the implementation.

## Test/Build Signals
Compile and link success for code calling `psp_v12_0_set_psp_funcs` is the main signal.
