# Research: sources/linux/drivers/iio/imu/inv_mpu6050/inv_mpu_i2c.c

## Purpose
This file is the I2C transport module for MPU6050-family devices. It creates the I2C regmap, calls the shared core probe, configures auxiliary-bus bypass behavior, exposes an optional I2C mux for external devices, and manages ACPI-created mux clients.

## Important APIs/data structures
- `inv_mpu_probe()` is the I2C probe function.
- `inv_mpu_i2c_aux_setup()` configures bypass and magnetometer-disable compatibility behavior.
- `inv_mpu_i2c_aux_bus()` decides whether the auxiliary bus should be exposed.
- `inv_mpu_id[]`, `inv_of_match[]`, and `inv_acpi_match[]` map firmware IDs to `enum inv_devices`.
- `inv_mpu_remove()` tears down mux clients/adapters.

## Control flow
Probe verifies SMBus block support, resolves chip type from firmware or I2C ID, creates an 8-bit I2C regmap, and calls `inv_mpu_core_probe()` with the I2C auxiliary setup callback. After core success, it inspects state; if an auxiliary bus should be exposed, it allocates a locked/gated I2C mux, adds adapter 0, and asks ACPI code to create a secondary client. Remove unregisters the client and mux adapter.

## Dependencies
It depends on I2C, I2C mux, IIO device state, firmware properties, regmap I2C, module tables, ACPI helper prototypes from `inv_mpu_iio.h`, and shared PM ops/core probe.

## Integration points
The shared core owns chip validation, IIO registration, PM, and sensor behavior. This module adds transport-specific auxiliary-bus handling and imports the `IIO_MPU6050` namespace.

## Risks
MPU9xxx magnetometer support conflicts with exposing the same auxiliary bus; the `i2c-gate` node disables internal magnetometer use for compatibility. Mux setup happens after core probe, so failures must clean up adapters. ACPI secondary client creation is optional and may silently skip if firmware lacks a secondary address.

## Test/build signals
Runtime signals include successful probe for all listed IDs/compatibles, correct mux adapter creation where expected, internal magnetometer disabled when `i2c-gate` is present, ACPI secondary client lifecycle, and clean remove without dangling mux clients.
