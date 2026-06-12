# Research: sources/linux/drivers/iio/accel/bmc150-accel-i2c.c

## Purpose

This file is the I2C transport driver for the BMC150 accelerometer core. It creates the I2C regmap, passes chip identity hints and IRQ information to the shared core, exposes I2C/ACPI/OF match tables, and contains ACPI-specific dual-accelerometer handling for some 2-in-1 systems.

## Important APIs/Data Structures

The primary entry points are `bmc150_accel_probe()` and `bmc150_accel_remove()`. `bmc150_accel_id[]`, `bmc150_accel_of_match[]`, and `bmc150_accel_acpi_match[]` bind supported names. Under `CONFIG_ACPI`, `dual250e_set_angle_args` and helper functions drive a DUAL250E `_DSM` used to re-enable keyboard/touchpad behavior on convertible devices with two accelerometers.

## Control Flow

Probe creates a regmap with `devm_regmap_init_i2c()` and determines whether block reads are supported from the I2C adapter capabilities. If an I2C ID is available, its name and `driver_data` provide a type hint. The driver then calls `bmc150_accel_core_probe()`. For ACPI-enumerated devices without an explicit I2C ID, it may instantiate a second I2C client from ACPI resource index 1, configure the second device IRQ, and install a delayed resume callback to call the firmware DSM after system resume.

## Dependencies

This wrapper depends on the shared BMC150 core, Linux I2C, regmap I2C support, ACPI helpers, and the IIO private state allocated by the core. ACPI dual-device support depends on `_DSM`, `i2c_acpi_new_device()`, and GPIO IRQ extraction from ACPI resources.

## Integration Points

It registers as `bmc150_accel_i2c` and imports namespace `IIO_BMC150`. The core owns IIO registration and PM behavior; this file supplies bus-specific regmap access and handles removal by first unregistering any ACPI-created second client, then calling `bmc150_accel_core_remove()`.

## Risks

The ACPI path is firmware-specific and intentionally bypasses normal DSM package wrapping because the target firmware expects a raw buffer. Dual-device creation must avoid recursion, which is why the code checks `!id`. Block-read capability controls FIFO support; incorrect adapter capability reporting could expose broken FIFO behavior or unnecessarily disable it.

## Test/Build Signals

Build with the BMC150 core and I2C support. Runtime checks include successful probe on ACPI, OF, and ID-table devices, raw reads through the core, hardware FIFO behavior on adapters with block reads, remove cleanup of the secondary ACPI client, and resume behavior on DUAL250E convertible hardware.
