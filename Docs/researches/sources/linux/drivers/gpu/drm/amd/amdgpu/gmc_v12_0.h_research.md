# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v12_0.h

## Purpose
This header publishes GMC v12.0 IP block declarations.

## Important APIs/data structures
It declares `gmc_v12_0_ip_funcs` as `const struct amd_ip_funcs` and `gmc_v12_0_ip_block` as `const struct amdgpu_ip_block_version`.

## Control flow
The file has no executable logic beyond its include guard.

## Dependencies
The includer must already have definitions or declarations for the AMDGPU IP function and IP block version structures.

## Integration points
AMDGPU IP discovery and device initialization tables use this header to reference the GMC v12.0 lifecycle implementation.

## Risks
The declaration does not encode hardware compatibility; the IP block table must select it correctly. Missing or mismatched implementation symbols would produce link failures.

## Test/build signals
Static signals are successful compilation and link resolution. Runtime coverage occurs when a GMC v12.0 device probes and executes the registered callbacks.
