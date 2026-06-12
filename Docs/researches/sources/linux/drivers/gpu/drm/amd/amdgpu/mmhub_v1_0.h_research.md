# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.h

## Purpose

This header exposes the MMHUB 1.0 implementation’s public function table and RAS descriptor.

## Important APIs/Data Structures

- `mmhub_v1_0_funcs` is declared as an external `const struct amdgpu_mmhub_funcs`.
- `mmhub_v1_0_ras` is declared as an external `struct amdgpu_mmhub_ras`.
- The include guard is `__MMHUB_V1_0_H__`.

## Control Flow

The header has no executable control flow. Runtime behavior begins when another AMDGPU component calls function pointers from `mmhub_v1_0_funcs` or RAS hooks from `mmhub_v1_0_ras`.

## Dependencies

Consumers must have declarations for `struct amdgpu_mmhub_funcs` and `struct amdgpu_mmhub_ras`, normally through AMDGPU MMHUB/RAS headers.

## Integration Points

ASIC selection code can include this header to register MMHUB 1.0 callbacks with GMC and to attach the MMHUB RAS block where supported.

## Risks

The header intentionally hides register-level helpers. Risk is limited to symbol drift or including it without the relevant struct declarations in scope.

## Test/Build Signals

Compiler and linker success confirm that the exported function table and RAS descriptor are defined by `mmhub_v1_0.c` and referenced with matching types.
