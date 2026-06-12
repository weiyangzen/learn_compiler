# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.h

## Purpose
This header declares the GFXHUB 12.0.0 callback table. It lets generic AMDGPU memory-management code select the v12.0 implementation without exposing its register-level details.

## Important APIs and Data Structures
- `extern const struct amdgpu_gfxhub_funcs gfxhub_v12_0_funcs` is the sole exported symbol.
- The include guard `__GFXHUB_V12_0_H__` protects against duplicate inclusion.

## Control Flow
The header contains no executable logic. Control reaches the v12.0 implementation when a caller uses the exported function table.

## Dependencies
Consumers must already have `struct amdgpu_gfxhub_funcs` declared. The implementation dependencies are intentionally hidden in the C file.

## Integration Points
This declaration is the integration point between GFXHUB version selection and the GC 12.0.0 GART/VM hub implementation.

## Risks
The risk surface is limited to symbol/type drift. Any new exported behavior must stay consistent with `amdgpu_gfxhub_funcs` and the definition in `gfxhub_v12_0.c`.

## Test and Build Signals
Successful compilation validates the declaration. Runtime validation is indirect through successful installation and invocation of `gfxhub_v12_0_funcs`.
