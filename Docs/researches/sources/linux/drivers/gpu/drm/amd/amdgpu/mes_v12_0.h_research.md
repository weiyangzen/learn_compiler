# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_0.h

## Purpose
This header declares the MES v12.0 IP block descriptor.

## Important APIs/data structures
The exported declaration is `mes_v12_0_ip_block`, a `const struct amdgpu_ip_block_version` implemented in `mes_v12_0.c`.

## Control flow
The header contains no runtime logic. It exposes the v12.0 MES implementation to AMDGPU IP setup code.

## Dependencies
Consumers must have `struct amdgpu_ip_block_version` declared before including or using this header. No local includes are provided.

## Integration points
The declaration allows ASIC-specific IP tables to register the MES v12.0 lifecycle callbacks and MES function table initialization implemented by the C file.

## Risks
The header does not encode whether unified MES, KIQ, or particular firmware load modes are supported. Those decisions must come from device setup and runtime state in the implementation.

## Test/build signals
Successful compilation of users referencing `mes_v12_0_ip_block` is the direct signal. Runtime validation is through MES v12 early/software/hardware init and queue-management packet completion.
