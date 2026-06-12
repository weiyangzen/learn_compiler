# Research: sources/linux/drivers/iio/imu/bmi323/bmi323_core.c

## Purpose
This file is the shared IIO core for the Bosch BMI323 6-axis IMU. It exposes accelerometer, gyroscope, temperature, step counter, FIFO, triggered-buffer, data-ready trigger, and motion/tap/step events through the IIO framework while leaving bus transport to the I2C and SPI wrappers.

## Important APIs/Data Structures
- `struct bmi323_data` holds the regmap, mount matrix, IRQ routing, trigger, FIFO timestamps, current ODRs, feature-event shadow state, runtime-PM save state, locking, FIFO buffer, scan buffer, and step counter scratch space.
- `bmi323_channels[]` defines 3-axis accelerometer, 3-axis gyroscope, temperature, step counter, and timestamp channels.
- `bmi323_hw[]`, `bmi323_accel_scale[]`, `bmi323_gyro_scale[]`, `bmi323_acc_gyro_odr[]`, and `bmi323_accel_gyro_avrg[]` encode per-sensor register bases and available scale, sampling-frequency, and averaging values.
- Event handlers include `bmi323_write_event_config()`, `bmi323_read_event_config()`, `bmi323_write_event_value()`, and `bmi323_read_event_value()`.
- Buffer and trigger paths are implemented by `bmi323_buffer_ops`, `bmi323_trigger_ops`, `bmi323_irq_thread_handler()`, and `bmi323_trigger_handler()`.
- Exported entry points are `bmi323_core_probe()` and `bmi323_core_pm_ops` in namespace `IIO_BMI323`.

## Control Flow
Probe allocates an IIO device, retrieves the regmap from the bus driver, resets and initializes the chip, configures bandwidth/power/feature engine state, optionally configures the interrupt pin and trigger, installs a triggered buffer, and registers the IIO device. Direct reads check error status, read the relevant data or temperature register, and return IIO-formatted values. Writes for ODR, scale, and oversampling claim direct mode before updating configuration registers.

FIFO mode is enabled by buffer postenable when not in triggered-buffer mode; the IRQ thread records FIFO timestamps, reads FIFO fill level and FIFO data, reconstructs per-sample timestamps, and pushes scan frames. Data-ready mode routes accelerometer and gyroscope DRDY to the IIO trigger, which reads either all six channels in one bulk read or selected channels individually. Event configuration programs extended registers for motion, no-motion, tap, double tap, and step watermark interrupts, then the IRQ thread pushes matching IIO events.

## Dependencies
- Uses regmap for all bus-independent register access; `bmi323_i2c.c` and `bmi323_spi.c` supply the regmap implementation.
- Uses IIO core, IIO triggered buffers, IIO triggers, IIO events, sysfs attributes, and mount-matrix helpers.
- Depends on BMI323 register and bit definitions from `bmi323.h`.
- Uses runtime PM, regulators, device properties, threaded IRQs, mutexes, unaligned helpers, and little-endian data handling.

## Integration Points
- Bus wrappers call `bmi323_core_probe()` and reference `bmi323_core_pm_ops`.
- The IIO ABI exposes raw readings, scale, sampling frequency, oversampling ratio, FIFO watermark state, step count, and event controls.
- Interrupt mapping registers connect BMI323 INT1/INT2 to FIFO watermark, DRDY, motion, no-motion, tap, and step watermark signals.
- Runtime suspend/resume saves and restores normal and extended register state so feature/event configuration survives low-power transitions.

## Risks
- Extended-register accesses must be serialized and cannot be interleaved with other register traffic; the driver relies on `data->mutex` for this.
- FIFO buffering requires accelerometer and gyroscope ODRs to match; mismatched ODRs produce dummy frames and are rejected.
- Tap and step features require accelerometer ODR of at least 200 Hz.
- FIFO timestamps are approximated from interrupt timing and sample period, so latency or missed interrupts can affect sample timing.
- ACPI/firmware IRQ pin configuration and interrupt polarity need to match board wiring for events and buffering to work.

## Test/Build Signals
- Build coverage should include `CONFIG_BMI323_I2C` and `CONFIG_BMI323_SPI` consumers so exported core symbols and PM ops link.
- Runtime signals include successful chip reset/ID validation, IIO registration, direct reads for accel/gyro/temp/steps, accepted scale/ODR writes, matching accel/gyro ODR before FIFO enable, FIFO frames delivered on watermark interrupts, and IIO events emitted for motion, tap, and step watermark.
