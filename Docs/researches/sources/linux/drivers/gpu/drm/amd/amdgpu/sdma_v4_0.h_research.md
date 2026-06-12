# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.h

## Purpose

This header exposes the public declarations for the SDMA v4.0 AMDGPU implementation. It lets other AMDGPU source files reference the v4.0 IP function table and IP block descriptor without depending on implementation-local register, firmware, ring, or RAS details.

## Important APIs and Data Structures

- `sdma_v4_0_ip_funcs`: external `struct amd_ip_funcs` declaration for the SDMA v4.0 lifecycle callbacks.
- `sdma_v4_0_ip_block`: external `struct amdgpu_ip_block_version` declaration identifying the SDMA v4.0 IP block.
- Include guard `__SDMA_V4_0_H__`.

The header is intentionally small. Ring callback tables, buffer callbacks, VM PTE callbacks, IRQ handlers, and RAS state are private to `sdma_v4_0.c` or exported through other version-specific headers such as `sdma_v4_4.h`.

## Control Flow

There is no runtime control flow in this header. Compile-time behavior is limited to the include guard. Runtime control enters the implementation when a caller uses `sdma_v4_0_ip_block` or `sdma_v4_0_ip_funcs` and the AMDGPU IP manager invokes the corresponding function pointers.

## Dependencies

Including code must already know the AMDGPU core declarations for `struct amd_ip_funcs` and `struct amdgpu_ip_block_version`. The header itself does not include `amdgpu.h`, so it depends on surrounding include order in AMDGPU source files.

## Integration Points

- ASIC/IP registration code can include this header to add the SDMA v4.0 block to an IP list.
- The declared symbols resolve to definitions in `sdma_v4_0.c`.
- Consumers may use the function table directly when sharing lifecycle behavior, though normal integration uses the IP block descriptor.

## Risks

- Missing AMDGPU core type declarations before this header can produce compile errors.
- The header does not expose the v4.4.0 RAS object used by `sdma_v4_0.c`; that integration is declared separately in `sdma_v4_4.h`.
- External users should not assume all SDMA 4.x variants use this descriptor, because `sdma_v4_4_2.h` declares a separate IP block for later variants.

## Test and Build Signals

Successful compile and link of references to `sdma_v4_0_ip_funcs` or `sdma_v4_0_ip_block` validate this header. Runtime validation belongs to `sdma_v4_0.c` ring tests and IP lifecycle paths, not to the header itself.
