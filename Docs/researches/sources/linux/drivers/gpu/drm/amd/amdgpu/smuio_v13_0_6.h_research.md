# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_6.h

## Purpose
`smuio_v13_0_6.h` publishes the SMUIO v13.0.6 function table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v13_0_6_funcs`.

## Control flow
There is no executable logic.

## Dependencies
Depends on SOC15 common AMDGPU definitions.

## Integration points
Used by ASIC setup to install SMUIO v13.0.6 ROM offset callbacks.

## Risks
The function table is minimal; callers must check optional callbacks before use.

## Test/build signals
Compile/link success and working ROM offset callbacks are the relevant signals.
