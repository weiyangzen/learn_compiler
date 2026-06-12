# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.h

## Purpose

This header exposes the public declarations for the SDMA v4.4.2 AMDGPU implementation. It declares the normal IP lifecycle function table, the IP block descriptor, and XCP-specific callbacks used for partition-aware suspend/resume of selected SDMA instances.

## Important APIs and Data Structures

- `sdma_v4_4_2_ip_funcs`: external `struct amd_ip_funcs` declaration for SDMA v4.4.2 lifecycle operations.
- `sdma_v4_4_2_ip_block`: external `struct amdgpu_ip_block_version` declaration for the SDMA v4.4.2 block.
- `sdma_v4_4_2_xcp_funcs`: external `struct amdgpu_xcp_ip_funcs` declaration with suspend/resume callbacks for instance masks.
- Include guard `__SDMA_V4_4_2_H__`.

Implementation-local ring callbacks, buffer callbacks, VM PTE callbacks, IRQ source functions, reset helpers, and RAS data remain private to `sdma_v4_4_2.c`.

## Control Flow

There is no executable control flow in the header. Compile-time behavior is the include guard plus declarations. Runtime flow starts when IP registration code references `sdma_v4_4_2_ip_block` or when XCP code references `sdma_v4_4_2_xcp_funcs` and invokes the callback tables defined in the C file.

## Dependencies

Including code must already have declarations for `struct amd_ip_funcs`, `struct amdgpu_ip_block_version`, and `struct amdgpu_xcp_ip_funcs`. The header does not include the AMDGPU core or XCP headers itself, so it depends on surrounding AMDGPU include order.

## Integration Points

- AMDGPU IP discovery or ASIC setup uses `sdma_v4_4_2_ip_block` to register this SDMA generation.
- Code that needs direct lifecycle callbacks can refer to `sdma_v4_4_2_ip_funcs`.
- XCP partition management uses `sdma_v4_4_2_xcp_funcs` to suspend or resume selected SDMA instance masks.
- All symbols resolve to definitions in `sdma_v4_4_2.c`.

## Risks

- Include-order sensitivity can cause build errors if required struct types are not visible before this header.
- The header name is tied to v4.4.2, but the C implementation also handles v4.4.4 and v4.4.5 firmware/IP behavior; users should check implementation branches rather than infer version coverage from the filename alone.
- XCP callbacks are declared unconditionally here, so consumers must still use them only in contexts where XCP partitioning is valid.

## Test and Build Signals

Successful compile and link of users referencing the three exported symbols validate this header. Runtime signals belong to the C implementation: IP lifecycle init/fini, ring tests, XCP suspend/resume, reset-mask setup, and RAS operations.
