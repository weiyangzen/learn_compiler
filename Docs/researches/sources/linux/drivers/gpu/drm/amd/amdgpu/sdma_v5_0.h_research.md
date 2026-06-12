# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.h

## Purpose

`sdma_v5_0.h` is the public header for the SDMA 5.0 AMDGPU IP block implementation. It exposes the IP block descriptor implemented in `sdma_v5_0.c` so the wider AMDGPU driver can register and invoke the SDMA 5.0 lifecycle.

## Important APIs/Data Structures

- Include guard: `__SDMA_V5_0_H__`.
- `extern const struct amdgpu_ip_block_version sdma_v5_0_ip_block;`: the only exported symbol from this header. The structure identifies the SDMA block type, version `5.0.0`, and its function table in the implementation file.

The header does not define local structs, enums, macros beyond the guard, or inline helpers.

## Control Flow

There is no executable control flow. The compilation unit that includes this header can reference `sdma_v5_0_ip_block`; actual behavior is driven by the function pointers in the implementation file.

## Dependencies

The header assumes `struct amdgpu_ip_block_version` is visible before or during compilation through other AMDGPU headers. It does not include that type itself, so include ordering is controlled by the surrounding driver code.

## Integration Points

The exported `sdma_v5_0_ip_block` is the integration point between SDMA 5.0 support and AMDGPU IP block registration. Consumers can select this descriptor for matching SDMA hardware and hand it to the common IP lifecycle machinery.

## Risks

- The header intentionally keeps declarations minimal; any consumer expecting ring funcs, buffer funcs, or helper routines must use the IP block descriptor rather than direct helper declarations.
- Because the header does not include the definition of `struct amdgpu_ip_block_version`, it depends on existing include order. Moving it into a standalone context without prior AMDGPU type declarations would fail to compile.

## Test/Build Signals

The build signal is successful compilation/linking of consumers that reference `sdma_v5_0_ip_block` and successful resolution to the definition in `sdma_v5_0.c`. There are no direct runtime tests in this header; runtime validation comes from the SDMA 5.0 implementation's IP lifecycle and ring tests.
