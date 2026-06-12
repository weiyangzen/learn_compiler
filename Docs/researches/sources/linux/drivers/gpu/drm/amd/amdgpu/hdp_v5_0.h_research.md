# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v5_0.h

## Purpose
This header declares the HDP v5.0 function table for AMDGPU generation setup code.

## Important APIs/Data Structures
The only exported symbol is `hdp_v5_0_funcs`, a `const struct amdgpu_hdp_funcs`. It represents the v5.0 implementation's flush, invalidate, clock-gating, state query, and register initialization callbacks.

## Control Flow
There is no runtime control flow. Include guards wrap the declaration, and consumers call into the implementation only after assigning the function table to an AMDGPU device.

## Dependencies
The header includes `soc15_common.h` and depends on AMDGPU HDP function type definitions being available in the build context.

## Integration Points
The declaration is used by ASIC/IP setup code that binds HDP v5.0 hardware to `adev->hdp.funcs`. Once bound, common AMDGPU HDP and power-management helpers dispatch through it.

## Risks
Risk is limited to declaration/definition mismatch or using this table for an incompatible HDP generation whose registers differ.

## Test/Build Signals
Compile and link success for `hdp_v5_0_funcs` are the build signals. Runtime signals are successful HDP cache invalidation and clock-gating operations on HDP v5.0 hardware.
