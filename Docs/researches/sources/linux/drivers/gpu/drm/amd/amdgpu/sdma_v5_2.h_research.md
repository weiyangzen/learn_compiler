# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.h

## Purpose

`sdma_v5_2.h` is the public declaration header for the AMDGPU SDMA 5.2 IP block. It exposes the implementation's IP block descriptor to the rest of the driver.

## Important APIs/Data Structures

- Include guard: `__SDMA_V5_2_H__`.
- `extern const struct amdgpu_ip_block_version sdma_v5_2_ip_block;`: the sole exported symbol. The implementation defines it as the SDMA 5.2 AMDGPU IP block descriptor.

No helper functions, local structs, enums, or additional macros are defined in this header.

## Control Flow

There is no control flow in the header. Runtime behavior starts when another driver component registers or invokes the exported `sdma_v5_2_ip_block` and follows the function table defined in `sdma_v5_2.c`.

## Dependencies

The header depends on the surrounding include context for the declaration of `struct amdgpu_ip_block_version`. It does not include AMDGPU core headers directly.

## Integration Points

The `sdma_v5_2_ip_block` declaration is the integration point for hardware-selection code that needs to register SDMA 5.2 support with the AMDGPU IP block lifecycle.

## Risks

- The header is intentionally minimal; direct access to SDMA 5.2 implementation helpers is not available outside `sdma_v5_2.c`.
- Standalone inclusion without a visible `struct amdgpu_ip_block_version` declaration would fail compilation.

## Test/Build Signals

The relevant build signal is successful linkage of any consumer reference to `sdma_v5_2_ip_block` against the definition in `sdma_v5_2.c`. Runtime test signals come from the implementation's ring tests and hardware lifecycle, not from this header.
