# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smu_v11_0_i2c.h

## Purpose
`smu_v11_0_i2c.h` declares the SMU v11 I2C adapter control lifecycle.

## Important APIs/data structures
- Forward-declares `struct amdgpu_device`.
- Declares `smu_v11_0_i2c_control_init(struct amdgpu_device *adev)`.
- Declares `smu_v11_0_i2c_control_fini(struct amdgpu_device *adev)`.

## Control flow
No executable logic is present. The header exposes init/fini calls used by platform or power-management setup.

## Dependencies
It includes `<linux/types.h>` and relies on AMDGPU code to provide the full `amdgpu_device` definition at call sites.

## Integration points
Callers use these functions to register and unregister the Linux I2C adapter backed by SMUIO v11 hardware.

## Risks
The narrow API hides adapter ownership details; callers must not assume more than one bus or bypass the lifecycle pairing.

## Test/build signals
Successful compilation and linking confirm the contract. Runtime confirmation is adapter registration and RAS/FRU EEPROM bus assignment by the implementation.
