# Research: sources/linux/drivers/iio/imu/bmi160/bmi160_core.c

## Purpose

This file is the bus-independent Bosch BMI160/BMI120 IIO IMU driver core. It manages regulators, chip reset/init, regmap-backed raw data reads, scale and output-data-rate controls, triggered-buffer capture, mount matrix metadata, data-ready IRQ trigger setup, and runtime power management.

## Important APIs/Data Structures

- `struct bmi160_data` from `bmi160.h` is the per-device state used throughout the core.
- `bmi160_regmap_config` defines 8-bit register/value access and is exported for bus wrappers.
- Register metadata is grouped in `struct bmi160_regs` and `bmi160_regs[]` for accelerometer and gyroscope data, config, range, masks, and PMU commands.
- Scale and ODR tables (`bmi160_accel_scale`, `bmi160_gyro_scale`, `bmi160_accel_odr`, `bmi160_gyro_odr`) map IIO values to hardware bitfields.
- `bmi160_read_raw()` and `bmi160_write_raw()` implement raw, scale, and sampling-frequency attributes.
- `bmi160_trigger_handler()` reads active scan channels into the aligned buffer and pushes timestamped samples.
- `bmi160_core_probe()` is the exported common probe entry for both bus drivers.

## Control Flow

- Probe allocates an IIO device, stores the regmap, obtains `vdd` and `vddio`, reads the mount matrix, initializes the chip, registers a cleanup action, fills IIO metadata, sets up a triggered buffer, optionally configures a named `INT1` or `INT2` trigger, and registers the IIO device.
- Chip initialization enables regulators, issues a soft reset, performs the SPI dummy read when requested, reads and checks the chip ID, then powers accelerometer and gyroscope into normal mode.
- Direct reads select the sensor by IIO channel type, bulk-read a little-endian 16-bit sample, sign-extend it, and return the IIO value type.
- Scale and ODR writes scan the static tables for an exact IIO value match and update the corresponding range or config bitfields.
- IRQ setup reads the firmware-named interrupt, configures pin polarity/edge/open-drain behavior, maps data-ready to that pin, allocates an IIO trigger, and requests `iio_trigger_generic_data_rdy_poll`.

## Dependencies

- Depends on regmap, regulators, IIO core, IIO triggered buffers, IIO mount matrix support, IRQ APIs, firmware node APIs, and runtime PM helpers.
- Bus wrappers provide the initialized regmap and indicate whether SPI-specific post-reset handling is needed.

## Integration Points

- I2C and SPI frontends call `bmi160_core_probe()` and import namespace `IIO_BMI160`.
- IIO userspace sees accelerometer and angular-velocity channels with raw, scale, sampling-frequency, available values, mount matrix extension info, and buffered timestamped capture.
- Firmware may supply named interrupts `INT1` or `INT2` and `drive-open-drain`.
- Regulators named `vdd` and `vddio` are required by the core.

## Risks

- The trigger handler assumes scan index ordering matches contiguous data registers from magnetometer base through gyro/accel locations. Channel layout changes must preserve or revisit that arithmetic.
- The chip-ID mismatch only warns after `bmi160_check_chip_id()` returns an error; the current flow continues with `ret` overwritten by later setup, so unsupported IDs may still probe.
- Configuration writes need datasheet-mandated delays; replacing `bmi160_write_conf_reg()` with plain updates could break sequential register writes.
- IRQ type values are interpreted as `IRQF_TRIGGER_*`; firmware with incompatible trigger flags fails IRQ setup.
- PM/runtime suspend relies on power-mode commands and regulator cleanup staying synchronized.

## Test/Build Signals

- Build signal: exports `bmi160_regmap_config`, `bmi160_enable_irq`, `bmi160_core_probe`, and `bmi160_core_pm_ops` in namespace `IIO_BMI160`.
- Probe signal: regulators enable, soft reset completes, chip ID can be read, and the IIO device registers.
- Runtime signal: raw reads return signed 16-bit values, scale/ODR writes accept only advertised values, and buffered capture pushes timestamped scans.
- IRQ signal: systems with named `INT1`/`INT2` should expose a registered IIO trigger; systems without IRQ should still register direct-mode IIO data.
