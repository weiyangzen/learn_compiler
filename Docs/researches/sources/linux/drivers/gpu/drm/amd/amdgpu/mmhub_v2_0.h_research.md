# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.h

## Purpose

This header exposes the MMHUB 2.0-family function table to AMDGPU code that selects MMHUB implementations.

## Important APIs/Data Structures

- `mmhub_v2_0_funcs` is declared as an external `const struct amdgpu_mmhub_funcs`.
- The include guard is `__MMHUB_V2_0_H__`.

## Control Flow

The header contains no executable code. Consumers call into MMHUB 2.0 behavior through the exported function table defined in `mmhub_v2_0.c`.

## Dependencies

The including translation unit must have `struct amdgpu_mmhub_funcs` declared. No RAS descriptor is declared by this header.

## Integration Points

ASIC selection and GMC/MMHUB setup paths use this declaration to install MMHUB 2.0 callbacks.

## Risks

Because this is declaration-only, the primary risks are missing type declarations at include sites or symbol mismatch with the implementation.

## Test/Build Signals

Compiler/linker success confirms the function-table symbol is visible and defined. Runtime coverage comes from users of `mmhub_v2_0_funcs`.
