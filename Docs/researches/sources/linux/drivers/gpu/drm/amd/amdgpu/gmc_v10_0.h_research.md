# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.h

## Purpose
This header publishes the GMC v10.0 IP block interfaces to the AMDGPU IP discovery and initialization code.

## Important APIs/data structures
It declares `gmc_v10_0_ip_funcs` as `const struct amd_ip_funcs` and `gmc_v10_0_ip_block` as `const struct amdgpu_ip_block_version`.

## Control flow
The file contains an include guard and external declarations only.

## Dependencies
The includer must provide declarations for `struct amd_ip_funcs` and `struct amdgpu_ip_block_version`.

## Integration points
AMDGPU IP block assembly code can reference this header to register the GMC v10.0 lifecycle callbacks and version descriptor.

## Risks
The header cannot enforce that the v10.0 IP block is used only with compatible hardware. Include order and link availability of the implementation remain necessary build assumptions.

## Test/build signals
Successful compilation of IP block tables and link resolution of both exported symbols are the primary static signals. Runtime coverage begins when the driver probes a GMC v10.0 device and invokes the lifecycle callbacks.
