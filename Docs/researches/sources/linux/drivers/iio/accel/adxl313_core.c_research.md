# Research: sources/linux/drivers/iio/accel/adxl313_core.c

## Purpose
`adxl313_core.c` implements the shared IIO driver logic for ADXL312, ADXL313, and ADXL314 3-axis accelerometers. It handles regmap access policies, chip identification, setup, raw acceleration reads, scale/calibration/sample-frequency controls, activity/inactivity events, optional FIFO buffering, interrupt routing, and IIO device registration.

## Important APIs/Data Structures
- Exported regmap access tables describe readable/writable registers for ADXL312/313/314.
- `adxl313_is_volatile_reg()` marks live data, FIFO status, and interrupt source registers as volatile for regmap caching.
- `adxl31x_chip_info[]` provides per-variant name, type, scale factor, range/reset support, and ID-check function.
- `adxl313_channels[]` exposes X/Y/Z acceleration channels plus fake OR/AND event channels for activity/inactivity.
- `adxl313_odr_freqs[]` maps supported output data rates to BW_RATE field values.
- `adxl313_info` wires IIO callbacks for raw reads/writes, events, available sampling frequencies, FIFO watermark, and debugfs register access.
- `adxl313_buffer_ops` controls FIFO mode transitions for buffered capture.
- `adxl313_core_probe()` is the exported probe entry used by I2C and SPI frontends.

## Control Flow
The exported probe allocates an IIO device, initializes `struct adxl313_data`, sets channel metadata and scan masks, and calls `adxl313_setup()`. Setup optionally performs a software reset, runs a bus-specific setup callback, checks device IDs, configures maximum/full-resolution range where supported, and enables measurement mode. Probe then looks for firmware IRQs named `INT1` or `INT2`. Without an interrupt, it forces FIFO bypass mode. With an interrupt, it maps data-ready/activity/inactivity/watermark/overrun interrupts to the selected pin, writes safe default activity/inactivity thresholds, sets up a kfifo buffer, requests a threaded IRQ, and registers the IIO device.

Raw reads bulk-read axis data under a mutex and sign-extend values, expose a fixed per-chip scale, read calibration offsets, and report current output data rate. Raw writes adjust calibration bias or sampling frequency. Event callbacks map IIO activity/inactivity settings to threshold, period, AC/DC coupling, enable, and link-bit register operations. Buffered operation switches the FIFO into stream mode when enabled, drains FIFO samples on watermark IRQs, pushes three-axis samples to IIO buffers, and resets/drains the FIFO on unhandled events or overrun.

## Dependencies
- IIO core, IIO events, kfifo buffer support, and IIO DMA alignment rules.
- Regmap with MAPLE cache and access tables supplied to bus frontends.
- Firmware node IRQ lookup by names `INT1` and `INT2`.
- Linux bitfield, overflow, units, property, interrupt, and mutex helpers.

## Integration Points
- Called by `adxl313_i2c.c` and `adxl313_spi.c` after transport-specific regmap initialization.
- Exports `adxl313_core_probe()`, `adxl313_is_volatile_reg()`, regmap tables, and chip info under namespace `IIO_ADXL313`.
- Built as `adxl313_core.o` when `CONFIG_ADXL313` is selected by a bus frontend.
- Exposes IIO sysfs/event/buffer/debugfs behavior to userspace.

## Risks
- IRQ-less probe deliberately disables FIFO/interrupt generation; feature expectations differ depending on firmware IRQ descriptions.
- FIFO handling assumes full XYZ samples and resets the FIFO on ambiguous interrupt states to recover from misconfiguration.
- Event register helpers must keep activity and inactivity AC/DC/link-bit state consistent; invalid combinations can produce hardware behavior that userspace does not expect.
- Calibration bias conversion uses an 8-bit offset scaled by four; range checks protect writes but unit interpretation remains hardware-specific.
- Regmap access tables differ by chip variant; wrong `chip_info` selection can block legal registers or expose unavailable ones.

## Test/Build Signals
- Requires a bus frontend selecting `CONFIG_ADXL313`, `REGMAP_I2C` or `REGMAP_SPI`, and IIO core support.
- Build should export namespace `IIO_ADXL313` symbols for both bus frontends.
- Probe testing should cover ADXL312/313/314 match data, optional soft reset, ID warning paths, IRQ-less FIFO bypass, and IRQ-backed buffered mode.
- Runtime checks should include raw X/Y/Z reads, sample-frequency read/write, calibration bias read/write, activity/inactivity event enable/value/period controls, watermark setting, and FIFO overrun recovery.
