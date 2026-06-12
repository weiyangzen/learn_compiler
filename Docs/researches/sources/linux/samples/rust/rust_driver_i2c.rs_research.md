# Research: sources/linux/samples/rust/rust_driver_i2c.rs

## Purpose
Show a Rust I2C driver with ACPI, I2C, and OF match tables.

## Important APIs/Data Structures
Uses `i2c::Driver`, `I2cClient<Core>`, `acpi_device_table!`, `i2c_device_table!`, `of_device_table!`, and `module_i2c_driver!`.

## Control Flow
The I2C core matches a device by ACPI ID `LNUXBEEF`, I2C name `rust_driver_i2c`, or OF compatible `test,rust_driver_i2c`. Probe logs and optionally prints match info. Shutdown and unbind log lifecycle events.

## Dependencies
Requires Rust and built-in I2C support (`I2C=y`).

## Integration Points
Connects Rust driver traits to the kernel I2C bus and firmware match mechanisms.

## Risks
It performs no device transactions, so it only validates binding/lifecycle paths.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DRIVER_I2C`; probe, shutdown, and unbind logs are runtime indicators.
