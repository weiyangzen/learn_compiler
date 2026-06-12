# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v13_0.h

## Purpose
`smuio_v13_0.h` publishes the SMUIO v13.0 function table.

## Important APIs/data structures
- Includes `soc15_common.h`.
- Declares `extern const struct amdgpu_smuio_funcs smuio_v13_0_funcs`.

## Control flow
No executable flow is present.

## Dependencies
Depends on SOC15 common AMDGPU definitions for `amdgpu_smuio_funcs`.

## Integration points
Device setup uses this declaration to install SMUIO v13.0 callbacks.

## Risks
The header cannot enforce register-version matching; wrong table selection is a runtime hardware-programming risk.

## Test/build signals
Compile/link success and working ROM/topology callbacks on SMUIO v13.0 devices are the test signals.
