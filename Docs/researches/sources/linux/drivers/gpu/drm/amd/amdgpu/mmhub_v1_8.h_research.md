# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.h

## Purpose

This header exposes MMHUB 1.8 public descriptors: the MMHUB function table and the RAS block descriptor.

## Important APIs/Data Structures

- `mmhub_v1_8_funcs` is declared as an external `const struct amdgpu_mmhub_funcs`.
- `mmhub_v1_8_ras` is declared as an external `struct amdgpu_mmhub_ras`.
- The include guard is `__MMHUB_V1_8_H__`.

## Control Flow

No code executes from this header. Device initialization and RAS registration code use these declarations to reach the implementation in `mmhub_v1_8.c`.

## Dependencies

Including code must have declarations for `struct amdgpu_mmhub_funcs` and `struct amdgpu_mmhub_ras`. The header does not include AMDGPU core headers directly.

## Integration Points

The symbols are intended for ASIC selection tables and RAS setup paths that need the MMHUB 1.8 implementation.

## Risks

The file is a declaration-only boundary. Main risks are type visibility and symbol-name drift between header and implementation.

## Test/Build Signals

Compilation and linking verify that the declarations match implementation symbols. Runtime behavior is validated through the exported callbacks.
