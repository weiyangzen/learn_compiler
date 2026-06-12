# Research: sources/linux/drivers/iio/accel/adxl345_core.c

## Purpose
`adxl345_core.c` implements the shared IIO driver for ADXL345 and ADXL375 3-axis accelerometers. It provides raw acceleration reads, scale/range and output data rate control, calibration offsets, activity/inactivity events, single/double tap gesture events, FIFO-buffered capture, interrupt handling, and common probe/setup logic used by I2C and SPI frontends.

## Important APIs/Data Structures
- `struct adxl345_state` holds chip info, regmap, FIFO delay mode, watermark/FIFO mode, cached inactivity and tap timings, and an aligned FIFO buffer.
- Event helper enums and register tables map IIO event types to tap, activity, inactivity, threshold, AC/DC, and timing registers.
- `adxl345_channels[]` declares X/Y/Z acceleration channels with event specs plus a fake all-axis inactivity channel.
- `adxl345_scan_masks[]` requires X/Y/Z to be scanned together.
- `adxl345_is_volatile_reg()` marks data, activity/tap status, FIFO status, and interrupt source registers volatile.
- `adxl345_info` wires IIO raw, available, event, debugfs, format, and hardware FIFO callbacks.
- `adxl345_buffer_ops` switches FIFO stream/bypass mode when IIO buffering is enabled/disabled.
- `adxl345_core_probe()` is exported to bus frontends.

## Control Flow
Probe allocates an IIO device, retrieves match data from the bus device, initializes default tap timing/threshold state, sets channels and scan masks, configures a conservative 200 Hz ODR and 16 g range, disables interrupts, runs optional bus setup, enables full-resolution data format, validates the device ID, enables measurement mode, and registers a managed powerdown action. If firmware provides an `INT1` or `INT2` IRQ, the driver maps interrupts to that line, writes default activity/inactivity/tap thresholds, sets up a kfifo buffer, and requests a threaded IRQ. Without an IRQ, it forces FIFO bypass mode.

Raw IIO reads bulk-read little-endian axis data, read current scale/range, calibration offsets, or sample frequency. Raw writes temporarily put the sensor into standby, update calibration, sample frequency, or range, and re-enable measurement. Event callbacks translate userspace controls for activity/inactivity, AC/DC adaptive magnitude, tap enablement, thresholds, periods, and tap timing into register writes. IRQ handling reads axis source status when relevant, reads interrupt source, pushes IIO events for tap/activity/inactivity/free-fall, drains FIFO samples on watermark, and resets FIFO on errors or overrun.

## Dependencies
- IIO core, IIO events, IIO kfifo buffer support, and debugfs register access.
- Regmap transport supplied by I2C/SPI frontends.
- Firmware IRQ lookup by names `INT1` and `INT2`.
- Linux units, bitfield, interrupt, and delay helpers.

## Integration Points
- Called by `adxl345_i2c.c` and `adxl345_spi.c`.
- Exports `adxl345_core_probe()` and `adxl345_is_volatile_reg()` in namespace `IIO_ADXL345`.
- Built as `adxl345_core.o` when `CONFIG_ADXL345` is selected by a bus frontend.
- Exposes IIO sysfs, events, hardware FIFO buffering, and debugfs register access to userspace.

## Risks
- Many event helpers cache values such as inactivity threshold and tap timing; cached state must stay synchronized with register writes.
- The driver disables measurement before writes and must reliably re-enable it on successful paths.
- FIFO draining requires an extra delay for SPI above 1.5 MHz; incorrect frontend delay selection can corrupt FIFO reads.
- `ADXL345` and `ADXL375` differ in scale but share ID and event logic, so match data must be correct.
- Interrupt routing depends on firmware IRQ naming and the INT map register’s inverted convention.

## Test/Build Signals
- Requires a selected bus frontend and shared IIO/regmap support.
- Build should export namespace `IIO_ADXL345` symbols and produce `adxl345_core`.
- Probe tests should cover valid/invalid device ID, optional bus setup, IRQ-less FIFO bypass, INT1/INT2 routing, and managed powerdown.
- Runtime checks should include raw reads, scale/range availability and writes, sample-frequency availability/writes, calibration bias, activity/inactivity events, tap events, FIFO watermark capture, overrun recovery, and SPI high-speed FIFO delay behavior.
