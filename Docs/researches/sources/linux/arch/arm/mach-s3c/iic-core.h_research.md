# Research: sources/linux/arch/arm/mach-s3c/iic-core.h

## Purpose
Provides tiny core-only helpers for renaming the legacy Samsung I2C platform devices.

## Important APIs/Data Structures
- `s3c_i2c0_setname()` unconditionally rewrites `s3c_device_i2c0.name`.
- `s3c_i2c1_setname()` conditionally rewrites `s3c_device_i2c1.name` when `CONFIG_S3C_DEV_I2C1` is enabled.

## Control Flow
These are simple inline setters used by CPU or board init code when a different device name is required for compatibility with a particular I2C driver.

## Dependencies
Relies on the global platform-device definitions existing elsewhere in the Samsung device layer.

## Integration Points
Used by the core support code and legacy machine init, not by ordinary drivers.

## Risks
Because the functions mutate global platform-device names, callers need to do so before device registration or the rename has no effect.

## Test/Build Signals
Indirect validation comes from the expected I2C device names appearing during legacy board registration.
