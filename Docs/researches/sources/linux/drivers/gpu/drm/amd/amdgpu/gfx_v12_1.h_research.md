# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.h

## Purpose

`gfx_v12_1.h` is the public local header for the AMDGPU GFX 12.1 IP block implementation. It exposes the two externally consumed symbols implemented in `gfx_v12_1.c`: the IP block version descriptor and XCP partition callback table.

The header intentionally contains no hardware programming details. It is a narrow registration boundary so other AMDGPU compilation units can refer to the GFX 12.1 block without including the full implementation file.

## Important APIs and Data Structures

- `extern const struct amdgpu_ip_block_version gfx_v12_1_ip_block;` declares the AMDGPU IP-block descriptor. The implementation describes a GFX block with major/minor/revision `12.1.0` and points at the block lifecycle functions.
- `extern struct amdgpu_xcp_ip_funcs gfx_v12_1_xcp_funcs;` declares the XCP partition suspend/resume function table. The implementation resumes or suspends selected XCC instances through an instance mask.
- The include guard `__GFX_V12_1_H__` prevents duplicate declarations.

The header relies on the including translation unit having declarations for `struct amdgpu_ip_block_version` and `struct amdgpu_xcp_ip_funcs` available from broader AMDGPU headers.

## Control Flow

There is no executable control flow in this header. At compile time, it allows other code to bind to the GFX 12.1 implementation symbols. At runtime, consumers use `gfx_v12_1_ip_block` to enter the standard AMDGPU IP lifecycle and use `gfx_v12_1_xcp_funcs` for partition-level GFX suspend/resume.

## Dependencies

The header has no explicit `#include` lines beyond its own guard. Its declarations depend on AMDGPU core type definitions being visible before or alongside this header. In practice, `gfx_v12_1.c` includes AMDGPU core headers before including this file.

## Integration Points

- Device/IP discovery code can register or select `gfx_v12_1_ip_block`.
- XCP partition management can call through `gfx_v12_1_xcp_funcs`.
- The implementation file includes this header to keep exported symbol declarations consistent with definitions.

## Risks

- Because this header does not include the AMDGPU type definitions it references, include-order mistakes in new consumers could produce incomplete type errors.
- Any signature change in `amdgpu_ip_block_version` or `amdgpu_xcp_ip_funcs` usage must be reflected by the implementation and all consumers.
- The small surface is deliberate; adding implementation details here would increase coupling across AMDGPU GFX versions.

## Test and Build Signals

- Successful kernel compilation validates that the exported symbols match their definitions in `gfx_v12_1.c` and that all consumers see the required struct declarations.
- Link success validates that exactly one definition of `gfx_v12_1_ip_block` and `gfx_v12_1_xcp_funcs` is present.
- There are no direct runtime tests for this header; runtime coverage comes through IP block registration and XCP partition suspend/resume paths.
