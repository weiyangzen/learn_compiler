# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vega10_ih.h

## Purpose
This header exposes Vega10 IH IP block registration symbols to the rest of AMDGPU.

## Important APIs/Data Structures
It declares `extern const struct amd_ip_funcs vega10_ih_ip_funcs` and `extern const struct amdgpu_ip_block_version vega10_ih_ip_block`.

## Control Flow
There is no executable control flow. The header is a guarded declaration file.

## Dependencies
Consumers need definitions of `struct amd_ip_funcs` and `struct amdgpu_ip_block_version` from AMDGPU core headers before using these declarations.

## Integration Points
AMDGPU device/IP initialization code can reference `vega10_ih_ip_funcs` or the full `vega10_ih_ip_block`. The matching implementation includes this header to keep symbol declarations consistent.

## Risks
The header has no local includes, so it depends on correct include order by consumers. There are no constants here to version the IH block beyond the implementation's exported descriptor.

## Test/Build Signals
Compilation and linking should resolve both externs from `vega10_ih.c`. Runtime validation belongs to the IH implementation lifecycle.
