# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/rc_calc.h

## Purpose
This header exposes the DSC rate-control calculation entry point and imports the DML FPU calculator type definitions required by callers.

## Important APIs/Data Structures
It includes `dml/dsc/rc_calc_fpu.h`, which supplies `struct rc_params` and related enums, and declares `calc_rc_params`.

## Control Flow
There is no runtime logic. The include relationship makes DML RC data types visible to DSC code, while implementation details remain in `rc_calc.c`.

## Dependencies
The dependency on `rc_calc_fpu.h` brings in floating-point DSC calculation declarations. Consumers must be built in an environment where AMD DC FPU support is handled correctly.

## Integration Points
`dcn20_dsc.c` includes this header to allocate `struct rc_params`, call `calc_rc_params`, and apply optional RC parameter overrides.

## Risks
Because it exposes DML FPU types directly, changes in DML RC structs ripple into DSC hardware programming code. Include-order or configuration mismatches can break non-FP builds.

## Test/Build Signals
Build coverage should include all DSC backends and both `CONFIG_DRM_AMD_DC_FP` configurations. Functional signals are generated PPS RC fields matching DRM helper expectations.
