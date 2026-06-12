# Research: sources/linux/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0.h

## Purpose

This header defines the private shared interface between the LSM9DS0 core and its I2C/SPI transport wrappers. It carries the per-device wrapper state and declares the core probe function.

## Important APIs/Data Structures

- `struct st_lsm9ds0` stores the parent device, selected chip name, IRQ, accelerometer and magnetometer IIO device pointers, and regulator pointers.
- `st_lsm9ds0_probe()` is the core entry point called by transport wrappers after creating a regmap.
- Forward declarations avoid exposing implementation details of regmap, regulator, and IIO structures.

## Control Flow

- I2C and SPI probes allocate and fill `struct st_lsm9ds0`, then pass it with a bus-backed regmap into `st_lsm9ds0_probe()`.
- The core fills `accel` and `magn` with allocated IIO devices during probe.

## Dependencies

- Core and transport files supply concrete includes for device, regmap, regulator, and IIO APIs.
- Common ST sensor libraries consume the IIO device private data created in the core.

## Integration Points

- Included by `st_lsm9ds0_core.c`, `st_lsm9ds0_i2c.c`, and `st_lsm9ds0_spi.c`.
- Provides a minimal ABI between bus wrappers and shared probe logic.

## Risks

- The `vdd` and `vdd_io` fields are present but the core uses bulk regulator enable without storing handles, so these fields are currently unused state.
- The `name` field must match names recognized by both common ST accelerometer and magnetometer settings lookups.

## Test/Build Signals

- Build signal: transports compile by seeing `struct st_lsm9ds0` and the probe prototype.
- Runtime signal: after successful probe, both `accel` and `magn` pointers should be populated.
- Integration signal: names supplied by bus wrappers must resolve through common ST sensor settings.
