# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v9_0.h

## Purpose
`smuio_v9_0.h` exposes the SMUIO v9 function table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v9_0_funcs`.

## Control flow
No executable flow is present.

## Dependencies
Depends on SOC15 common AMDGPU definitions for the SMUIO function table type.

## Integration points
ASIC setup uses this declaration to select SMUIO v9 ROM and clock-gating callbacks.

## Risks
Selecting this table for the wrong hardware revision can misaddress ROM or clock-gating registers.

## Test/build signals
Successful linking and correct ROM/clock-gating behavior on SMUIO v9 hardware are the relevant signals.
