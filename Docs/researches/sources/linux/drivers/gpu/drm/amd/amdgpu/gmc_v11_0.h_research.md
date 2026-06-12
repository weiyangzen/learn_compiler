# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.h

## Purpose
This header exposes the GMC v11.0 IP block declarations.

## Important APIs/data structures
It declares `gmc_v11_0_ip_funcs` and `gmc_v11_0_ip_block`, typed as `const struct amd_ip_funcs` and `const struct amdgpu_ip_block_version`.

## Control flow
No runtime logic is present. The include guard controls duplicate inclusion.

## Dependencies
The header relies on prior declarations of the AMDGPU IP function and IP block version structures.

## Integration points
AMDGPU IP discovery or static IP block tables can include this header to register GMC v11.0 lifecycle callbacks.

## Risks
Incorrect IP block selection would call GMC v11.0 callbacks on incompatible hardware. The thin header also depends on include order for type visibility.

## Test/build signals
Compile/link checks confirm that the declarations match `gmc_v11_0.c`. Runtime coverage comes from probing GC 11/GMC v11 hardware.
