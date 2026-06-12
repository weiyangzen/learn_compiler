# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_core.c

## Purpose

This file is the shared ST LSM6DSx IMU core. It contains the per-chip settings table, validates hardware identity, initializes regulators and device registers, exposes accelerometer/gyroscope IIO devices, handles raw ABI and events, configures IRQ/FIFO or software-triggered buffers, supports sensor-hub probing, and implements system sleep PM.

## Important APIs/Data Structures

- `st_lsm6dsx_sensor_settings[]` is the central per-chip table covering IDs, WHOAMI values, channels, ODR/full-scale tables, FIFO ops, timestamp settings, sensor-hub settings, IRQ registers, and event sources.
- `st_lsm6dsx_check_whoami()` selects the settings entry by requested hardware ID and WHOAMI register value.
- `st_lsm6dsx_set_full_scale()`, `st_lsm6dsx_check_odr()`, `st_lsm6dsx_set_odr()`, and `st_lsm6dsx_sensor_set_enable()` implement common sensor configuration.
- `st_lsm6dsx_read_raw()` and `st_lsm6dsx_write_raw()` implement IIO raw, scale, and sampling frequency ABI.
- Event helpers implement wakeup and tap event configuration/reporting.
- `st_lsm6dsx_irq_setup()` and `st_lsm6dsx_handler_thread()` configure and service shared IRQs.
- `st_lsm6dsx_probe()` is exported to I2C/SPI/I3C bus wrappers.
- `st_lsm6dsx_pm_ops` provides suspend/resume behavior.

## Control Flow

- Probe allocates shared hardware state, initializes locks and regulators, allocates a FIFO read buffer, validates chip identity, allocates accelerometer and gyroscope IIO devices, resets and initializes hardware, probes external sensor-hub devices when available, sets up IRQ/FIFO or software-triggered buffers, reads ACPI/firmware mount matrix, registers all IIO devices, and enables wakeup if requested.
- Direct raw reads claim direct mode, enable the sensor, wait several ODR periods for settling, read the channel register, disable the sensor, and return the sample.
- Sampling-frequency writes validate the requested ODR against the settings table and update both sensor and FIFO ODR state; scale writes program the full-scale register and update `sensor->gain`.
- Event configuration routes event sources to the selected interrupt pin, enables accelerometer power as needed, updates per-axis event masks, and reports events from IRQ status registers.
- IRQ handling first reports motion/tap events, then drains hardware FIFO repeatedly to avoid missed edge interrupts.
- Suspend disables enabled sensors unless they are needed as wakeup event sources; resume restores suspended sensors and FIFO state.

## Dependencies

- Regmap, regulators, IRQ subsystem, firmware properties, and optional platform data.
- IIO core, events, buffers, triggered buffers, mount matrix helpers, and ACPI mount-matrix helper.
- FIFO support from `st_lsm6dsx_buffer.c` and sensor-hub support from `st_lsm6dsx_shub.c`.
- Bus wrappers supply the regmap, IRQ number, and hardware ID.

## Integration Points

- Exported `st_lsm6dsx_probe()` and `st_lsm6dsx_pm_ops` are consumed by I2C, SPI, and I3C wrappers.
- `st_lsm6dsx_fifo_setup()` is used when IRQ-backed FIFO support exists; otherwise software-triggered buffers are installed.
- `st_lsm6dsx_shub_probe()` can add external magnetometer IIO devices behind the IMU's embedded I2C controller.
- Orientation data comes from ACPI `ROTM` first, then generic firmware mount-matrix properties.

## Risks

- The settings table is large and sparse; a wrong register/mask entry can break only one chip variant in a hard-to-detect way.
- ODR dependency logic couples accelerometer and external sensor-hub devices because the accelerometer clocks hub transactions.
- IRQ setup rejects unsupported trigger types and relies on firmware/platform data for the selected interrupt pin.
- Event enablement can keep the accelerometer active even when normal sensor users request disable.
- Unknown or mismatched WHOAMI aborts probe, so ID tables and settings must remain synchronized.

## Test/Build Signals

- Build signal: exports `st_lsm6dsx_probe` and PM ops in namespace `IIO_LSM6DSX`.
- Probe signal: WHOAMI must match the selected hardware ID's settings entry.
- ABI signal: accelerometer and gyroscope devices should expose raw, scale, sampling frequency, available values, and mount matrix.
- IRQ/FIFO signal: devices with IRQ and FIFO ops should drain FIFO in the IRQ thread; devices without FIFO should use software-triggered buffers.
- PM signal: suspend/resume should preserve enabled sensors and FIFO operation, with IRQ wake enabled for wakeup-source event use.
