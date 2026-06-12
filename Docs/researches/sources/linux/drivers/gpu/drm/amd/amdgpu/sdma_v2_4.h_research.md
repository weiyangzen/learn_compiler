# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.h

## Purpose
`sdma_v2_4.h` exposes the SDMA 2.4 IP block descriptor to AMDGPU IP discovery/registration code.

## Important APIs/Data Structures
The header declares `extern const struct amdgpu_ip_block_version sdma_v2_4_ip_block;`.

## Control Flow
There is no runtime logic. The declared descriptor points to lifecycle callbacks implemented in `sdma_v2_4.c`.

## Dependencies
The header relies on `struct amdgpu_ip_block_version` being visible to includers; it does not include a defining header itself.

## Integration Points
AMDGPU ASIC/IP tables include this header to reference the SDMA 2.4 block descriptor during device initialization.

## Risks
Because the struct type is not declared in this header, include order matters for standalone inclusion. The descriptor declaration must remain synchronized with the definition in `sdma_v2_4.c`.

## Test/Build Signals
Compile and link success for IP block tables referencing `sdma_v2_4_ip_block` is the main signal; missing or mismatched definitions would produce compile or link errors.
