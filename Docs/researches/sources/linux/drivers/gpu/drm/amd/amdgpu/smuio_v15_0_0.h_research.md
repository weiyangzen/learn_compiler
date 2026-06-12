# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_0.h

## Purpose
`smuio_v15_0_0.h` publishes the SMUIO v15.0.0 function table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v15_0_0_funcs`.

## Control flow
There is no executable logic.

## Dependencies
Depends on SOC15 common AMDGPU declarations.

## Integration points
ASIC setup uses this table for SMUIO v15.0.0 clock counter support.

## Risks
Consumers must handle absent optional callbacks such as ROM offsets or topology ID.

## Test/build signals
Compile/link success and valid clock-counter reads are the main signals.
