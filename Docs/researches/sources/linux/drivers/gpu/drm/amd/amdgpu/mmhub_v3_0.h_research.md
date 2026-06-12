# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0.h

## Purpose

This header exposes the MMHUB 3.0 function table declaration.

## Important APIs/Data Structures

- `mmhub_v3_0_funcs` is declared as an external `const struct amdgpu_mmhub_funcs`.
- The include guard is `__MMHUB_V3_0_H__`.

## Control Flow

The header has no executable behavior. Callers use the declared function table to reach MMHUB 3.0 operations implemented in `mmhub_v3_0.c`.

## Dependencies

The including code must have `struct amdgpu_mmhub_funcs` declared by AMDGPU headers.

## Integration Points

ASIC selection and GMC/MMHUB setup paths include this header when they need to install MMHUB 3.0 callbacks.

## Risks

The declaration-only boundary keeps private helpers hidden. The relevant risk is a symbol or type mismatch between this header and the implementation.

## Test/Build Signals

Compilation and linking confirm the declaration is valid and the implementation defines the symbol. Runtime coverage is through `mmhub_v3_0_funcs`.
