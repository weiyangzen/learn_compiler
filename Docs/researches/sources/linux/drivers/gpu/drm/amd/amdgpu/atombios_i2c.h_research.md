# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_i2c.h

## Purpose
`atombios_i2c.h` declares the ATOM BIOS-backed I2C transfer interface used by AMDGPU display and connector code.

## Important APIs/data structures
The header exposes `amdgpu_atombios_i2c_xfer` for adapter transfers, `amdgpu_atombios_i2c_func` for adapter capability reporting, and `amdgpu_atombios_i2c_channel_trans` for a direct one-byte channel transaction. It references `struct i2c_adapter`, `struct i2c_msg`, and `struct amdgpu_device`.

## Control flow
There is no runtime control flow in the header. The include guard is `__ATOMBIOS_I2C_H__`.

## Dependencies
Including code must already have the Linux I2C and AMDGPU device types available. The implementation depends on ATOM command-table execution and `ProcessI2cChannelTransaction` structures.

## Integration points
The declarations allow AMDGPU I2C adapter setup code to install ATOM BIOS transfer and capability callbacks, and allow display code to issue direct firmware-mediated I2C writes.

## Risks
The API does not express the ATOM table transaction-size limits or slave-address formatting difference between the normal transfer path and the direct helper. Incorrect caller assumptions can lead to failed I2C operations despite successful compilation.

## Test/build signals
The header's main validation is compile/link success for users of the ATOM I2C backend. Functional validation is through DDC reads, bus probes, and direct display-device I2C transactions on ATOM BIOS-backed hardware.
