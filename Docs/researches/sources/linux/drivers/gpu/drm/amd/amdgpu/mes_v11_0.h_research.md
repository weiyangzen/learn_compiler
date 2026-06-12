# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.h

## Purpose
This header declares the MES v11.0 IP block descriptor.

## Important APIs/data structures
The only exported symbol is `mes_v11_0_ip_block`, a `const struct amdgpu_ip_block_version` implemented in `mes_v11_0.c`.

## Control flow
There is no executable control flow. The declaration lets AMDGPU IP discovery and ASIC setup code reference the v11.0 MES implementation.

## Dependencies
The header assumes the IP block type is declared by the including compilation unit. It does not include broader AMDGPU headers itself.

## Integration points
The symbol integrates the v11.0 MES implementation with the AMDGPU IP block table, enabling early/software/hardware lifecycle callbacks from the C file.

## Risks
The header exposes only the block descriptor, so all capability decisions must come from ASIC setup and the implementation. Include order must provide `struct amdgpu_ip_block_version`.

## Test/build signals
Successful compilation of ASIC code that references `mes_v11_0_ip_block` is the build signal. Runtime validation is through MES v11 IP initialization and queue-management behavior.
