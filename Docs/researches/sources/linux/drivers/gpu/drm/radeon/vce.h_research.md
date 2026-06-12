# Research: sources/linux/drivers/gpu/drm/radeon/vce.h

## Purpose
`vce.h` is a private Radeon VCE header declaring generation-specific media clock-gating control helpers. It lets DPM and ASIC code enable or disable VCE medium-grain clock gating without exposing VCE implementation details.

## Important APIs/Data Structures
- Forward declaration: `struct radeon_device`.
- Declared functions: `vce_v1_0_enable_mgcg()` and `vce_v2_0_enable_mgcg()`.
- No data structures are defined beyond the device forward declaration.

## Control Flow
- This header has no control flow.
- Callers select the VCE generation-specific function and pass `enable=true` or `false`.

## Dependencies
- Requires including C files to already know the `bool` type.
- Implemented by `vce_v1_0.c` and `vce_v2_0.c`.

## Integration Points
- Included by `trinity_dpm.c`, `vce_v1_0.c`, and `vce_v2_0.c`.
- Provides a narrow coupling point between Radeon DPM code and VCE register programming.

## Risks
- The API exposes only generation version, so callers must dispatch to the matching generation correctly.
- It controls only clock gating; firmware loading, BO sizing, ring pointers, and resume/start are declared elsewhere.

## Test/Build Signals
- Build validation comes from resolving both declared functions against their C implementations.
- Runtime validation is indirect through VCE power-management behavior during DPM changes.
