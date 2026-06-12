# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_8.h

## Purpose
`smuio_v15_0_8.h` publishes the SMUIO v15.0.8 callback table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v15_0_8_funcs`.

## Control flow
The header is declaration-only.

## Dependencies
It depends on SOC15 common definitions for `struct amdgpu_smuio_funcs`.

## Integration points
ASIC setup selects this table for SMUIO v15.0.8 devices.

## Risks
The header does not indicate which optional callbacks are implemented; consumers must use the function table contract defensively.

## Test/build signals
Compile/link success and valid SMUIO v15.0.8 callback behavior are the key signals.
