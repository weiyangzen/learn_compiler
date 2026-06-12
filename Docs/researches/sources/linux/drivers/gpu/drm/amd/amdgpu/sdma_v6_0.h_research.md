# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.h

## Purpose

`sdma_v6_0.h` is the public declaration header for AMDGPU SDMA 6.0 support. It exposes both the SDMA 6.0 IP function table and the IP block descriptor implemented in `sdma_v6_0.c`.

## Important APIs/Data Structures

- Include guard: `__SDMA_V6_0_H__`.
- `extern const struct amd_ip_funcs sdma_v6_0_ip_funcs;`: exposes the SDMA 6.0 lifecycle/function table directly.
- `extern const struct amdgpu_ip_block_version sdma_v6_0_ip_block;`: exposes the SDMA 6.0 IP block descriptor.

The header does not define local structures, enums, helper functions, or packet/register constants.

## Control Flow

There is no executable control flow in the header. Consumers that register `sdma_v6_0_ip_block` or use `sdma_v6_0_ip_funcs` drive control flow through function pointers defined in `sdma_v6_0.c`.

## Dependencies

The header assumes `struct amd_ip_funcs` and `struct amdgpu_ip_block_version` are declared by the including context. It does not include AMDGPU core headers directly.

## Integration Points

`sdma_v6_0_ip_block` integrates SDMA 6.0 with AMDGPU IP block registration. The additional `sdma_v6_0_ip_funcs` declaration allows code to reference the SDMA 6.0 function table independently of the block descriptor, which differs from the v5.0/v5.2 headers in this subset.

## Risks

- The header depends on prior type declarations for both exported struct types; standalone inclusion without those types will fail.
- Because it exposes the function table symbol as well as the block descriptor, external code can couple more tightly to SDMA 6.0 implementation details than with the v5.x headers.

## Test/Build Signals

The main build signal is successful linkage of references to `sdma_v6_0_ip_funcs` and `sdma_v6_0_ip_block` against definitions in `sdma_v6_0.c`. Runtime validation is supplied by the SDMA 6.0 implementation's hardware lifecycle, ring tests, soft-reset checks, and IRQ paths.
