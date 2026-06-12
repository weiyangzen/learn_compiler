# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v5_2.h

## Purpose
This header declares the HDP v5.2 function table for AMDGPU hardware setup.

## Important APIs/Data Structures
The only exported symbol is `hdp_v5_2_funcs`, a `const struct amdgpu_hdp_funcs` implemented in `hdp_v5_2.c`.

## Control Flow
There is no executable logic. Include guards protect the declaration, and runtime behavior is reached through the assigned function table.

## Dependencies
The header includes `soc15_common.h` and relies on AMDGPU HDP type definitions from the broader include context.

## Integration Points
ASIC/IP setup code uses the declaration to assign v5.2 HDP callbacks to `adev->hdp.funcs`. Common HDP flush and clock-gating code then dispatches through that pointer.

## Risks
The main risks are symbol mismatch and assigning the v5.2 table on hardware whose HDP register layout is not compatible.

## Test/Build Signals
Build success should resolve `hdp_v5_2_funcs`. Runtime smoke tests should exercise HDP flush and clock-gating query/update on v5.2 hardware.
