# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v11_0.h

## Purpose
`psp_v11_0.h` declares the PSP v11 function-table installer.

## Important APIs/Data Structures
The only exported symbol is `void psp_v11_0_set_psp_funcs(struct psp_context *psp);`, with `struct psp_context` supplied by `amdgpu_psp.h`.

## Control Flow
There is no executable flow in the header. It enables common PSP setup code to bind version-specific callbacks.

## Dependencies
The header depends directly on `amdgpu_psp.h`.

## Integration Points
It connects PSP version selection code to `psp_v11_0.c`, where the actual callback table is defined.

## Risks
The header is intentionally narrow; all behavior is hidden behind the setter. If the implementation omits a callback needed by common PSP code, the header will not expose that mismatch.

## Test/Build Signals
Compilation of PSP version dispatch code is the main signal. Link errors would identify a missing implementation of the declared setter.
