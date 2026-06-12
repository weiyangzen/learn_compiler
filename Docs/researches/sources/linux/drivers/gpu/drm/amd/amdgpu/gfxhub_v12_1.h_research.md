# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.h

## Purpose
This header exposes GFXHUB 12.1 callback tables for both generic GFXHUB operations and XCP-aware partition operations. It is the public declaration layer for `gfxhub_v12_1.c`.

## Important APIs and Data Structures
- `extern const struct amdgpu_gfxhub_funcs gfxhub_v12_1_funcs` declares the VM/GART callback table.
- `extern struct amdgpu_xcp_ip_funcs gfxhub_v12_1_xcp_funcs` declares per-instance suspend/resume hooks.
- The include guard `__GFXHUB_V12_1_H__` prevents duplicate declarations.

## Control Flow
No executable logic exists in this header. Generic control enters through `gfxhub_v12_1_funcs`; partition-specific control enters through `gfxhub_v12_1_xcp_funcs`.

## Dependencies
Including code must know `struct amdgpu_gfxhub_funcs` and `struct amdgpu_xcp_ip_funcs`. The header avoids pulling in the implementation's register and SOC dependencies.

## Integration Points
This file links generic AMDGPU GFXHUB setup and XCP partition management to the GC 12.1 implementation.

## Risks
Declaration drift is the primary risk. Because two callback tables are exported, consumers must select the correct one for full-device VM hub setup versus partition instance lifecycle.

## Test and Build Signals
Successful compilation confirms symbol/type compatibility. Runtime validation is indirect through successful GFXHUB initialization and XCP suspend/resume invocation.
