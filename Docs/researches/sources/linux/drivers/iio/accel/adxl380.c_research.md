# Research: sources/linux/drivers/iio/accel/adxl380.c

## Purpose
This is the shared IIO core for ADXL318/319/380/382 accelerometers. It exposes acceleration and temperature channels, scale/ODR/filter/calibration controls, activity/inactivity and tap events, IRQ-driven FIFO buffering, and chip-variant metadata.

## Important APIs/data structures
`struct adxl380_state` stores regmap, chip info, mutex, range/ODR, FIFO watermark/set size, event timing and thresholds, tap configuration, IRQ mapping, LPF/HPF tables, and DMA-aligned FIFO buffer. `struct adxl380_chip_info` defines variant name, scale table, sample-frequency table, IIO info table, temperature offset, chip ID, and low-power support. Exported symbols include four chip-info instances, `adxl380_probe()`, and `adxl380_readable_noinc_reg()`.

## Control flow
Probe allocates state, enables `vddio` and `vsupply`, runs setup, creates a kfifo buffer with FIFO attributes, and registers the IIO device. Setup checks device IDs, soft-resets, enables all channels, configures streamed FIFO mode, enables all axes for activity/inactivity, configures INT0 or INT1 from firmware IRQ names, builds LPF/HPF tables, and enters measurement mode. IRQ handling reads status, pushes threshold and tap events, drains FIFO on watermark status, rounds entries to scan-set size, and pushes buffered samples.

## Dependencies
The core depends on regmap, IIO buffers/events/sysfs, kfifo buffers, regulators, firmware IRQ lookup, IRQ trigger-type helpers, units/unaligned helpers, and `adxl380.h`. I2C/SPI wrappers provide the bus regmap and chip-info match data.

## Integration points
IIO userspace sees accel raw/calibbias/scale/ODR/LPF/HPF attributes, temperature raw/scale/offset, event attributes for activity/inactivity and gestures, tap timing sysfs, debugfs register access, and hwfifo attributes. The transport wrappers call `adxl380_probe()` for all four variants. Firmware integration requires named `INT0` or `INT1` interrupts with level-high or level-low trigger type.

## Risks
Activity/inactivity can force VLP ODR on low-power-capable devices, changing sampling-frequency availability and measurement mode. Event and FIFO configuration requires standby transitions under the mutex. IRQ setup rejects edge-triggered interrupts. FIFO channel disabling/enabling during buffer transitions must be kept in sync with active scan masks. ID mismatches are warnings rather than hard probe failures for some checks.

## Test/build signals
Build signals include namespace exports/imports, kfifo buffer APIs, and firmware IRQ helpers. Runtime signals are regulator enable, ID reads, IRQ request, IIO registration, valid scale/frequency/filter availability per variant, event enable/readback, tap sysfs parsing, calibbias reads/writes, and FIFO watermark capture.
