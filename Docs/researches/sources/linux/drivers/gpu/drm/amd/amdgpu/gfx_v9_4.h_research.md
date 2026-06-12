# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4.h

## Purpose

This header exposes the GFX 9.4 RAS object to other AMDGPU translation units. It is a small declaration-only interface around the implementation in `gfx_v9_4.c`.

## Important APIs/Data Structures

- `extern struct amdgpu_gfx_ras gfx_v9_4_ras`: declares the hardware RAS block wrapper used by GFX 9.4 integration code.
- The include guard `__GFX_V9_4_H__` prevents duplicate declarations.

## Control Flow

There is no runtime control flow. The header participates only in compile-time declaration and inclusion.

## Dependencies

The type `struct amdgpu_gfx_ras` must be known to consumers, usually through AMDGPU GFX/RAS headers included before this file or by the including source. This file intentionally avoids pulling additional headers.

## Integration Points

- GFX initialization code can include this header and register `gfx_v9_4_ras` with the AMDGPU RAS framework.
- The object declared here is defined in `gfx_v9_4.c`, where it points to `gfx_v9_4_ras_ops`.

## Risks

- Missing prior declaration of `struct amdgpu_gfx_ras` in consumers can cause compile errors.
- This header exposes only the RAS object, not individual helper functions. New users that need more detailed GFX 9.4 behavior must either extend the interface or remain inside `gfx_v9_4.c`.

## Test/Build Signals

- Build signals are successful compilation and linkage of any source that includes this header and references `gfx_v9_4_ras`.
- Linkage must resolve the object from `gfx_v9_4.c`.
- Runtime validation is indirect: successful RAS registration should invoke the ops behind `gfx_v9_4_ras`.
