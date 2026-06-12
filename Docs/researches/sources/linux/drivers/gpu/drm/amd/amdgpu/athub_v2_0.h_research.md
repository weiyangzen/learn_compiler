# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v2_0.h

## Purpose
`athub_v2_0.h` declares the ATHUB v2.0 clock-gating entry points.

## Important APIs/Data Structures
- `athub_v2_0_set_clockgating()` applies an `enum amd_clockgating_state` to ATHUB v2.0 hardware.
- `athub_v2_0_get_clockgating()` reports active clock-gating flags to a caller-supplied `u64`.
- No local data structures are defined.

## Control Flow
There is no executable flow in the header; it provides the function contract implemented by `athub_v2_0.c`.

## Dependencies
The header relies on external definitions for AMDGPU device, clock-gating enum, and integer types.

## Integration Points
It is included by ATHUB v2.0 implementation users, typically ASIC or IP-block clock-gating tables in AMDGPU.

## Risks
- Include order must satisfy undeclared AMDGPU types.
- Generation-specific callers must choose the matching ATHUB header and implementation.

## Test/Build Signals
Compile success confirms signature agreement with implementation and callers. Runtime signals are the corresponding v2.0 set/get clock-gating behavior.
