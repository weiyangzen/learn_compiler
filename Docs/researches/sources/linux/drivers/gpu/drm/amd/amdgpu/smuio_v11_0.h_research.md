# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v11_0.h

## Purpose
`smuio_v11_0.h` publishes the SMUIO v11 callback table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v11_0_funcs`.

## Control flow
There is no executable flow. The header exposes the callback table implemented in `smuio_v11_0.c`.

## Dependencies
The declaration depends on `struct amdgpu_smuio_funcs` from SOC15 common AMDGPU definitions.

## Integration points
SOC15 ASIC setup can select `smuio_v11_0_funcs` for devices whose SMUIO block matches v11.0.

## Risks
The header does not encode version compatibility; callers must select it for the correct hardware generation.

## Test/build signals
Compile and link success prove the declaration is available. Runtime confirmation comes from successful ROM offset and clock-gating callbacks.
