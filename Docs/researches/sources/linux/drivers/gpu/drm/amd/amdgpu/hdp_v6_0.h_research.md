# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v6_0.h

## Purpose
This header declares the HDP v6 function table for AMDGPU setup code.

## Important APIs/Data Structures
The exported symbol is `hdp_v6_0_funcs`, a `const struct amdgpu_hdp_funcs` implemented in `hdp_v6_0.c`.

## Control Flow
There is no local runtime flow. The include guard wraps the function-table declaration used by generation binding code.

## Dependencies
The file includes `soc15_common.h` and depends on AMDGPU HDP type declarations in the include context.

## Integration Points
ASIC/IP setup assigns `hdp_v6_0_funcs` to `adev->hdp.funcs`, after which common HDP flush and power-management paths call the implementation.

## Risks
The declaration must remain synchronized with the implementation. Assigning this table to an incompatible HDP generation would skip generation-required invalidate or init hooks.

## Test/Build Signals
Compilation and link resolution of `hdp_v6_0_funcs` are the build checks. Runtime signals are successful generic HDP flush and clock-gating update/query on HDP v6 hardware.
