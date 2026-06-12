# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v14_0_2.h

## Purpose
`smuio_v14_0_2.h` exposes the SMUIO v14.0.2 callback table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v14_0_2_funcs`.

## Control flow
Declaration-only header.

## Dependencies
Requires SOC15 common definitions for the SMUIO function table.

## Integration points
ASIC setup uses this table for SMUIO v14.0.2 ROM and clock counter operations.

## Risks
Wrong table selection can read incompatible TSC or ROM registers.

## Test/build signals
Compile/link success and working ROM/counter callbacks are the relevant signals.
