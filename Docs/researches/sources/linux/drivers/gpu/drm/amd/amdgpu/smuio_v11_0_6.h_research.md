# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v11_0_6.h

## Purpose
`smuio_v11_0_6.h` exposes the SMUIO v11.0.6 function table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v11_0_6_funcs`.

## Control flow
The header has no executable flow.

## Dependencies
It requires the SOC15 common definition of `struct amdgpu_smuio_funcs`.

## Integration points
ASIC setup code can assign `smuio_v11_0_6_funcs` for devices with SMUIO 11.0.6.

## Risks
Using this table on a different SMUIO register layout could return wrong ROM offsets or touch the wrong clock-gating register.

## Test/build signals
Link success and successful SMUIO callback invocation on v11.0.6 hardware are the relevant signals.
