# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.h

## Purpose
This header declares the MMHUB 4.2.0 function table.

## Important APIs/Data Structures
It exports `extern const struct amdgpu_mmhub_funcs mmhub_v4_2_0_funcs;`. The related XCP function table is defined in the C file but is not declared here.

## Control Flow
There is no runtime flow; the include guard only handles multiple inclusion.

## Dependencies
Any consumer must have the `struct amdgpu_mmhub_funcs` type visible before including or using this declaration.

## Integration Points
ASIC initialization code uses this declaration to select MMHUB 4.2.0 behavior. The implementation includes it so the public function table definition stays consistent.

## Risks
Because the XCP helper table is not declared here, code needing `mmhub_v4_2_0_xcp_funcs` must obtain its declaration elsewhere or add one. The function-table declaration itself has normal include-order and link-availability risks.

## Test/Build Signals
Successful compile and link against `mmhub_v4_2_0_funcs` validate the header. Runtime validation belongs to the C implementation.
