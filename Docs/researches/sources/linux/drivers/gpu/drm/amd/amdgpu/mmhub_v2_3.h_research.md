# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.h

## Purpose

This header exposes the MMHUB 2.3 function table declaration.

## Important APIs/Data Structures

- `mmhub_v2_3_funcs` is declared as an external `const struct amdgpu_mmhub_funcs`.
- The include guard is `__MMHUB_V2_3_H__`.

## Control Flow

There is no executable control flow in this header. It provides the declaration needed for callers to install or reference the implementation’s callback table.

## Dependencies

Including code must provide the `struct amdgpu_mmhub_funcs` declaration through AMDGPU headers.

## Integration Points

ASIC selection code and GMC/MMHUB setup use `mmhub_v2_3_funcs` to route runtime operations to `mmhub_v2_3.c`.

## Risks

The header deliberately exposes no private helpers. Link-time failures will catch symbol-name or type mismatches.

## Test/Build Signals

Compilation and linking are the main checks for this file. Runtime validation happens through the exported callbacks.
