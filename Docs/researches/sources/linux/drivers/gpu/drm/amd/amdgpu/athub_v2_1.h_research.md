# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v2_1.h

## Purpose
`athub_v2_1.h` declares the ATHUB v2.1 clock-gating interface.

## Important APIs/Data Structures
- `athub_v2_1_set_clockgating()` applies ATHUB v2.1 clock-gating state.
- `athub_v2_1_get_clockgating()` reports active ATHUB v2.1 clock-gating flags.
- It defines no local structures or constants beyond the include guard.

## Control Flow
The header has no runtime control flow. It exposes the implementation functions to AMDGPU IP-block setup code.

## Dependencies
It expects AMDGPU core declarations for `struct amdgpu_device`, `enum amd_clockgating_state`, and `u64`.

## Integration Points
ASIC-specific IP block tables include this header when wiring ATHUB v2.1/v2.4 clock-gating callbacks.

## Risks
- The minimal header relies on include ordering for type visibility.
- Calling the v2.1 functions on a nonmatching generation would rely on implementation version checks and may no-op.

## Test/Build Signals
Build success validates signature compatibility. Runtime validation comes from ATHUB v2.1 clock-gating set/get operations.
