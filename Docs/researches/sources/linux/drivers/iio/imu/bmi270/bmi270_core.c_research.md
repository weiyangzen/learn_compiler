# Research: sources/linux/drivers/iio/imu/bmi270/bmi270_core.c

## Purpose

This file is the bus-independent Bosch BMI270/BMI260 IIO IMU driver core. It uploads required init firmware, configures accelerometer/gyroscope/temperature power and data rates, exposes raw and buffered motion data, implements step counter and motion/no-motion events, manages IRQ-triggered data-ready capture, and provides shared PM operations.

## Important APIs/Data Structures

- `struct bmi270_data` stores device/regmap pointers, chip info, IRQ pin, mutex, trigger, feature-page scratch value, step-counter state, and the aligned buffered sample structure.
- `struct bmi270_chip_info` instances `bmi260_chip_info` and `bmi270_chip_info` provide chip IDs and firmware init-data filenames.
- `bmi270_feature_regs[]` maps feature-register IDs to feature pages and addresses; feature helpers read/write/update those paged registers.
- Scale and ODR tables map IIO values to accelerometer and gyroscope hardware range/ODR bitfields.
- `bmi270_read_raw()`, `bmi270_write_raw()`, and `bmi270_read_avail()` implement direct IIO attributes for raw data, processed steps, scale, offset, sample frequency, and enable state.
- Event callbacks in `bmi270_info` implement any-motion, no-motion, and step-watermark configuration and value reads/writes.
- `bmi270_trigger_handler()` reads the buffered accel/gyro block, while `bmi270_irq_thread_handler()` demultiplexes data-ready and feature events.

## Control Flow

- Core probe allocates state, initializes the mutex, validates the chip ID, uploads firmware init data, configures IMU power/rates, fills IIO metadata, probes an optional named interrupt/trigger, installs the triggered buffer, and registers the IIO device.
- Firmware upload disables advanced power save, clears init-load completion, requests the chip-specific firmware blob, writes it to `INIT_DATA`, marks load done, waits for completion, and verifies internal status.
- IRQ probe looks for named `INT1` then `INT2`, converts IRQ trigger type into active-high/latch settings, configures pin output mode, allocates a trigger, requests a threaded IRQ, registers the trigger, disables any-motion axes by default, and records the selected pin.
- The threaded IRQ reads status registers, polls the IIO trigger on accel/gyro data-ready, and pushes IIO events for any motion, no motion, or step count watermark.
- Direct raw reads claim direct mode before reading sensor registers so buffered capture and direct access do not race.

## Dependencies

- Depends on regmap, firmware loader, IIO core, IIO triggered buffers, IRQ/fwnode APIs, mutex guards, PM runtime helpers, and endian helpers.
- Bus wrappers supply the regmap and initial chip info.
- Runtime requires the firmware blobs named `bmi260-init-data.fw` or `bmi270-init-data.fw`.

## Integration Points

- I2C and SPI wrappers call `bmi270_core_probe()` and import namespace `IIO_BMI270`.
- IIO exposes accelerometer and angular-velocity scan channels, temperature direct channel, step counter channel, motion/no-motion fake event channel, scan masks, available scale/ODR lists, and event attribute availability ranges.
- Firmware can provide named `INT1` or `INT2` interrupts and `drive-open-drain` pin configuration.
- PM callbacks write power-control bits to disable or re-enable sensor blocks during runtime suspend/resume.

## Risks

- Init firmware is mandatory; missing firmware produces probe failure even if register communication works.
- Feature register access is page-based and protected by `data->mutex`; new feature paths must preserve locking and page selection.
- `bmi270_enable_steps()` marks `steps_enabled` true after the first call and returns early thereafter, so disabling is not represented by that helper.
- IRQ setup returns success when no named interrupt exists, but event and trigger features that require `data->irq_pin` will fail or remain unavailable.
- Event threshold conversion depends on current accelerometer scale; changing scale after event configuration can change the physical meaning of existing raw thresholds.

## Test/Build Signals

- Build signal: exports chip info, `bmi270_core_probe`, and `bmi270_core_pm_ops` in namespace `IIO_BMI270`.
- Probe signal: chip ID read, firmware request/write/status check, IMU configuration, and IIO registration must all succeed.
- Runtime signal: raw accel/gyro/temp reads, advertised scale/ODR writes, buffered data-ready capture, and step/motion/no-motion events exercise the main paths.
- Firmware signal: failures mentioning init data or internal status point to missing firmware blobs or upload problems.
