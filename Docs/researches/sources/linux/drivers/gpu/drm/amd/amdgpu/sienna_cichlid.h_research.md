# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sienna_cichlid.h

## Purpose
`sienna_cichlid.h` exposes reset-control setup and teardown for Sienna Cichlid-class AMDGPU devices.

## Important APIs/data structures
- `sienna_cichlid_reset_init(struct amdgpu_device *adev)` allocates and installs reset control.
- `sienna_cichlid_reset_fini(struct amdgpu_device *adev)` releases reset control.

## Control flow
The header has no executable flow. It declares the two lifecycle functions implemented in `sienna_cichlid.c`.

## Dependencies
It includes `amdgpu.h` for `struct amdgpu_device` and reset-related type context.

## Integration points
ASIC setup code can call these functions to attach or remove the mode2 reset handler from `adev->reset_cntl`.

## Risks
The contract is narrow, but callers must pair init/fini and avoid double-freeing `adev->reset_cntl`.

## Test/build signals
Compile and link success confirm symbol availability. Runtime confirmation is successful mode2 reset handler registration and cleanup.
