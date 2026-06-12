# Research: sources/linux/drivers/iio/accel/bmc150-accel-core.c

## Purpose

This is the shared IIO core for Bosch BMC150-family accelerometers, including BMA222/BMA250/BMA280/BMC150/BMI055-style parts. It owns chip reset and identification, runtime/system power management, raw accel and temperature reads, scale and sampling frequency control, motion events, IIO triggers, and optional hardware FIFO support.

## Important APIs/Data Structures

The exported APIs are `bmc150_accel_core_probe()`, `bmc150_accel_core_remove()`, `bmc150_accel_pm_ops`, and `bmc150_regmap_conf` in namespace `IIO_BMC150`. `struct bmc150_accel_data` stores the regmap, regulators, IRQ, trigger state, interrupt users, FIFO state, timestamp history, mount matrix, and chip info. `struct bmc150_accel_chip_info` maps chip IDs to channel layouts and scale tables. IIO callbacks include `read_raw`, `write_raw`, event value/config handlers, trigger validation, `hwfifo_set_watermark`, and `hwfifo_flush_to_buffer`.

## Control Flow

Probe allocates an IIO device, reads orientation, enables `vdd`/`vddio`, resets the chip, reads the chip ID, sets normal mode, default bandwidth, range, slope threshold, and latched interrupt mode. It installs a triggered buffer, optionally requests a threaded IRQ and registers data-ready/any-motion triggers, enables runtime PM, and registers the IIO device. Direct reads resume the device, claim direct mode where needed, read registers, and autosuspend. IRQ top half timestamps and polls triggers; the thread flushes FIFO data or reports rate-of-change events. FIFO flush reads sample count, reconstructs timestamps from current/previous IRQ timing, demuxes active channels, and pushes samples.

## Dependencies

The file depends on Linux regmap, regulators, PM runtime, IIO core, IIO buffers/triggers/events, ACPI mount matrix helpers, and bus wrappers that provide a regmap. It also depends on hardware register semantics for reset, bandwidth, range, interrupt routing, FIFO status/data, and PMU modes.

## Integration Points

I2C and SPI front ends call `bmc150_accel_core_probe()` with the bus regmap, IRQ, type hint, name, and FIFO block-read capability. Userspace sees IIO accel channels, temperature, sampling frequency, scale, motion events, triggers, and optional hardware FIFO attributes. ACPI integration can provide orientation data and resume callbacks through the I2C wrapper.

## Risks

FIFO timestamp reconstruction assumes stable interrupt timing and can jitter if flushes are irregular. Interrupt user accounting and trigger/event sharing are stateful and protected by `data->mutex`; missing lock discipline would corrupt routing. Device IDs may be ambiguous, so firmware-provided names can disagree with chip ID. Runtime PM failures during buffer/event transitions may leave interrupts or FIFO partially configured.

## Test/Build Signals

Build requires `CONFIG_IIO`, regmap, regulator, and the selected bus module. Useful checks are module build for I2C/SPI wrappers, probe on supported hardware, raw axis/temp sysfs reads, scale and sampling-frequency writes, triggered buffer capture, FIFO watermark flush, runtime suspend/resume, and any-motion event delivery.
