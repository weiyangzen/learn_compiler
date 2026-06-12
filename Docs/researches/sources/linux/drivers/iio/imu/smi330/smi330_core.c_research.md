# Research: sources/linux/drivers/iio/imu/smi330/smi330_core.c

## Purpose

This file implements the shared Bosch SMI330 IIO IMU core. It exposes accelerometer, gyroscope, and temperature channels, handles raw/configuration ABI, performs device reset and initialization, configures optional data-ready interrupts, and provides triggered-buffer capture.

## Important APIs/Data Structures

- `struct smi330_data` stores the regmap, IRQ/operation config, optional IIO trigger, and timestamped scan buffer.
- `struct smi330_attributes` maps user-visible values to register encodings for ODR, scale/range, bandwidth, and averaging.
- `smi330_channels[]` and `smi330_avail_scan_masks[]` define six buffered accel/gyro channels, temperature direct channel, and timestamp support.
- `smi330_read_raw()`, `smi330_write_raw()`, `smi330_read_avail()`, and `smi330_write_raw_get_fmt()` implement the IIO ABI.
- `smi330_setup_irq()`, `smi330_register_irq()`, and `smi330_set_drdy_trigger_state()` configure INT1/INT2 data-ready routing.
- `smi330_core_probe()` is the exported entry used by bus wrappers.

## Control Flow

- Probe allocates an IIO device, soft-resets the chip, sets channel metadata and default polling mode, validates status/error registers, puts accelerometer and gyroscope into normal mode, attempts INT1/INT2 registration by fwnode name, sets up an optional data-ready trigger, installs a triggered buffer, and registers the IIO device.
- Raw reads claim direct mode, choose the data register by channel type and axis, read a 16-bit value via regmap, sign-extend it, and release direct mode.
- Attribute reads/writes translate between IIO values and packed register fields; writes check the error register for accelerometer or gyroscope configuration errors.
- Data-ready IRQ handling reads the interrupt status, timestamps the poll function, and polls the nested trigger when accel/gyro DRDY bits are set.
- The triggered-buffer handler bulk-reads six consecutive accel/gyro registers and pushes them with the stored timestamp.

## Dependencies

- Regmap with 8-bit registers, 16-bit little-endian values, provided by transport modules.
- IIO core, trigger, buffer, triggered-buffer, and trigger-consumer helpers.
- Device properties and fwnode IRQ lookup for named `INT1`/`INT2`.
- IRQ trigger flags and optional `drive-open-drain` property.

## Integration Points

- Exported `smi330_regmap_config` and `smi330_core_probe()` are consumed by `smi330_i2c.c` and `smi330_spi.c`.
- OF nodes can expose named `INT1` or `INT2` interrupts to enable hardware data-ready triggering; without them the device still supports direct reads and software-triggered buffers.
- IIO users see shared accel/gyro sampling frequency, scale, oversampling ratio, and low-pass filter frequency controls.

## Risks

- Unknown chip IDs only produce an informational message; non-SMI330-compatible devices may proceed until later failures.
- The IRQ setup accepts only explicit level/edge trigger types; missing firmware IRQ flags cause `-EINVAL`.
- I2C/SPI regmap framing must preserve 16-bit little-endian register values or channel reads and bulk buffer capture will be wrong.
- The bulk read assumes accel and gyro data registers are contiguous and ordered exactly like scan indices.
- `smi330_write_raw_get_fmt()` returns micro format for non-scale fields although several writable fields are plain integers, which should be checked against IIO expectations.

## Test/Build Signals

- Build signal: exports appear in namespace `IIO_SMI330`.
- Probe signal: soft reset, nonfatal chip ID read, POR status bit, and absence of fatal error should allow registration.
- ABI signal: `read_avail` should list scale, ODR, averaging, and bandwidth values.
- IRQ signal: enabling the trigger should program DRDY routing into `SMI330_INT_MAP2_REG`.
- Buffer signal: triggered reads should push six 16-bit accel/gyro samples plus timestamp.
