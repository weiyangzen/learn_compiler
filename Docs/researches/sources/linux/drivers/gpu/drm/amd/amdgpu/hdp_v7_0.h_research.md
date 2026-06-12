# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v7_0.h

## Purpose
This header declares the HDP v7 function table for AMDGPU generation setup.

## Important APIs/Data Structures
The only exported symbol is `hdp_v7_0_funcs`, a `const struct amdgpu_hdp_funcs` implemented in `hdp_v7_0.c`.

## Control Flow
There is no executable code. Include guards wrap the declaration, and runtime behavior enters through the function table after assignment to a device.

## Dependencies
The header includes `soc15_common.h` and relies on AMDGPU HDP type definitions in the normal include context.

## Integration Points
ASIC/IP setup uses this declaration to bind HDP v7 hardware to `adev->hdp.funcs`. Common HDP flush and clock-gating paths then call into the implementation.

## Risks
The small interface carries symbol mismatch and wrong-generation binding risks. The function table intentionally lacks invalidate/init callbacks, so integration code must handle absent optional operations.

## Test/Build Signals
Compilation and link resolution of `hdp_v7_0_funcs` are the relevant build checks. Runtime validation should exercise generic flush and HDP v7 clock-gating transitions.
