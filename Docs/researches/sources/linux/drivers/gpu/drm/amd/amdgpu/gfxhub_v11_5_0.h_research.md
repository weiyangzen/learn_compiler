# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.h

## Purpose
This header exposes the GFXHUB 11.5.0 function table to the rest of the AMDGPU driver. It is a small linkage boundary for the implementation in `gfxhub_v11_5_0.c`.

## Important APIs and Data Structures
- `extern const struct amdgpu_gfxhub_funcs gfxhub_v11_5_0_funcs` declares the callback table for FB location, MC FB offset, page table programming, GART enable/disable, fault defaults, and VM hub initialization.
- The include guard `__GFXHUB_V11_5_0_H__` prevents duplicate declarations.

## Control Flow
There is no executable control flow. Runtime behavior starts when a caller installs or invokes `gfxhub_v11_5_0_funcs`.

## Dependencies
The header expects the including context to know `struct amdgpu_gfxhub_funcs`. It intentionally avoids pulling in the full AMDGPU device or register headers.

## Integration Points
This header connects GFXHUB 11.5.0-specific VM/GART implementation code to generic GFXHUB selection and memory-management paths.

## Risks
The only direct risk is declaration drift from the definition in the C file or missing type visibility in consumers. Since it exposes a single table, feature expansion must happen in the shared `amdgpu_gfxhub_funcs` contract or in the implementation.

## Test and Build Signals
Successful compilation of consumers confirms symbol and type compatibility. Runtime validation happens through successful use of the function table during GART/VM hub initialization.
