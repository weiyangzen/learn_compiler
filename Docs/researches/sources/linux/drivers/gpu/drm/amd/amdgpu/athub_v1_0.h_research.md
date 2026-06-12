# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/athub_v1_0.h

## Purpose
`athub_v1_0.h` declares the public ATHUB v1 clock-gating interface.

## Important APIs/Data Structures
- `athub_v1_0_set_clockgating(struct amdgpu_device *adev, enum amd_clockgating_state state)` toggles ATHUB clock-gating state.
- `athub_v1_0_get_clockgating(struct amdgpu_device *adev, u64 *flags)` reports enabled ATHUB clock-gating features.
- The header uses only include guards and no local structures.

## Control Flow
The header has no runtime flow. It allows ATHUB v1 implementation to be wired into AMDGPU IP-block power-management code.

## Dependencies
It requires surrounding declarations of `struct amdgpu_device`, `enum amd_clockgating_state`, and `u64`, normally provided by AMDGPU core headers that include it.

## Integration Points
ASIC/IP block setup code includes this header to call ATHUB v1 clock-gating operations from common power-management paths.

## Risks
- Because it does not include AMDGPU core type definitions itself, include order must provide the required types.
- The API is version-specific; using it for other ATHUB generations would bypass generation-specific register differences.

## Test/Build Signals
Build success verifies the declarations match `athub_v1_0.c` and all callers. Runtime validation is indirect through successful ATHUB v1 clock-gating set/get behavior.
