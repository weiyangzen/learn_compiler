# Research: sources/linux/drivers/iio/accel/bmc150-accel.h

## Purpose

This header defines the shared interface and private state contract between the BMC150 accelerometer core and its I2C/SPI transport wrappers. It centralizes the exported probe/remove/PM/regmap symbols and the core state structures used by ACPI helper code in the I2C wrapper.

## Important APIs/Data Structures

`enum bmc150_type` provides a conservative type hint, currently distinguishing `BOSCH_UNKNOWN` and `BOSCH_BMC156`. `struct bmc150_accel_data` is the core state object: it stores regmap, IRQ, regulators, interrupt and trigger arrays, mutex, FIFO settings, scan buffers, bandwidth/range/slope configuration, event state, timestamps, chip info, optional second I2C device, resume callback, delayed work, and mount matrix. `struct bmc150_accel_interrupt` and `struct bmc150_accel_trigger` track interrupt sharing and IIO trigger setup. The exported functions are `bmc150_accel_core_probe()` and `bmc150_accel_core_remove()`.

## Control Flow

Bus wrappers include this header, create a regmap, and call `bmc150_accel_core_probe()` with device, IRQ, type/name hints, and block-read capability. The core stores all runtime state in `struct bmc150_accel_data`, and removal calls `bmc150_accel_core_remove()` using the same device.

## Dependencies

The header depends on Linux atomic operations, IIO, mutexes, regulators, workqueues, and basic type definitions. It forward-declares regmap, I2C client, chip info, and interrupt info structures to avoid exposing core implementation details.

## Integration Points

I2C-specific ACPI dual-accelerometer code accesses `second_device`, `resume_callback`, and `resume_work` through this shared state. Both bus wrappers import `bmc150_regmap_conf` and `bmc150_accel_pm_ops`, ensuring a single register and PM contract for all transports.

## Risks

Because the header exposes much of the core private state, wrappers can depend on internal layout. The comment on `enum bmc150_type` warns that firmware IDs are often unreliable; type hints should only override ambiguous chip detection when platform data is trustworthy.

## Test/Build Signals

Build signals are successful compilation of both transport wrappers against the core. ABI stability is internal to the kernel module set, but changes to `struct bmc150_accel_data` should be checked against ACPI helper usage in the I2C wrapper as well as the core.
