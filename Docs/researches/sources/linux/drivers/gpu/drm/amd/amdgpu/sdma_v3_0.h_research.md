# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.h

## Purpose

This header exposes the SDMA 3.x AMDGPU IP block descriptors implemented in `sdma_v3_0.c`. It is a narrow declaration file used by higher-level ASIC/IP registration code to refer to SDMA 3.0 and 3.1 blocks without including the implementation.

## Important APIs and Data Structures

- `sdma_v3_0_ip_block`: external `struct amdgpu_ip_block_version` declaration for SDMA major 3, minor 0, revision 0.
- `sdma_v3_1_ip_block`: external `struct amdgpu_ip_block_version` declaration for SDMA major 3, minor 1, revision 0.
- The include guard `__SDMA_V3_0_H__` prevents duplicate declarations.

The header does not define packet formats, register offsets, ring functions, or firmware data. Those details stay private to the C implementation or come from generated register/packet headers included by the C file.

## Control Flow

There is no executable control flow. Compile-time flow is limited to the include guard and two `extern` declarations. Runtime behavior begins when another compilation unit references one of these IP block descriptors and the AMDGPU IP manager invokes the function table contained in the descriptor.

## Dependencies

The declarations require `struct amdgpu_ip_block_version` to be visible to including code, normally via AMDGPU core headers included before or around this header. This file itself does not include `amdgpu.h`, keeping the header lightweight but relying on include-order discipline.

## Integration Points

- ASIC setup code can include this header to add SDMA 3.0 or 3.1 to an AMDGPU IP block list.
- The symbols resolve to the definitions in `sdma_v3_0.c`.
- The exposed block versions ultimately connect the IP manager to `sdma_v3_0_ip_funcs`.

## Risks

- Because the header forward-declares objects using AMDGPU core types without including their definitions, misuse in a compilation unit lacking the proper core includes can cause build errors.
- The two declarations share the same underlying implementation function table in the C file; consumers must not infer separate behavior solely from the exported names.
- No feature flags are declared here, so all ASIC differentiation happens at runtime in the C implementation.

## Test and Build Signals

Build validation is simply successful compilation and linkage of users that reference `sdma_v3_0_ip_block` or `sdma_v3_1_ip_block`. Linker errors would indicate that the matching C object was omitted. There are no direct unit or runtime tests for the header.
