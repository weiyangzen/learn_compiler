# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/lsdma_v6_0.h

## Purpose
This header declares the LSDMA v6.0 function table for use by higher-level AMDGPU LSDMA selection code.

## Important APIs/data structures
The only exported symbol is `lsdma_v6_0_funcs`, a `const struct amdgpu_lsdma_funcs`. It provides copy, fill, and memory power-gating callbacks implemented in `lsdma_v6_0.c`.

## Control flow
The header has no executable flow. It allows other compilation units to bind an AMDGPU device to the v6.0 LSDMA implementation.

## Dependencies
It includes `soc15_common.h`, which supplies common SOC15 declarations expected by LSDMA users and register access contexts.

## Integration points
The external function table integrates with AMDGPU LSDMA dispatch. Version-specific device setup can include this header and assign `adev` LSDMA operations to `lsdma_v6_0_funcs`.

## Risks
The header exposes no feature flags or capability metadata, so callers must know from ASIC/IP discovery that v6.0 supports the advertised callbacks. Any signature drift in `struct amdgpu_lsdma_funcs` requires this declaration and implementation to remain synchronized.

## Test/build signals
Successful compilation of users that reference `lsdma_v6_0_funcs` is the main signal. Runtime validation is provided by the implementation's PIO copy/fill completion paths.
