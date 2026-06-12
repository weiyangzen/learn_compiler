# Research: sources/linux/drivers/iio/accel/bma220_core.c

## Purpose
This is the shared IIO core for Bosch BMA220. It provides raw 3-axis acceleration reads, scale and low-pass filter controls, optional data-ready triggered buffering, regulator handling, reset/power sequencing, and PM operations.

## Important APIs/data structures
`struct bma220_data` stores regmap, mutex, cached LPF/range indexes, optional IIO trigger, and aligned scan buffer. The core exports `bma220_spi_regmap_config`, `bma220_i2c_regmap_config`, `bma220_common_probe()`, and `bma220_pm_ops`. IIO integration uses `bma220_channels`, `bma220_info`, `bma220_trigger_ops`, and a scan mask requiring all three accel axes.

## Control flow
Common probe allocates the IIO device, initializes regulators, reads chip ID, powers on by reading the suspend register, resets by reading the soft-reset register, initializes mutex and IIO metadata, optionally creates an IRQ-backed trigger, registers a deinit action, sets up a triggered buffer, and registers the device. Direct raw reads read one axis register and sign-extend the 6-bit value. Writes validate scale/filter values against tables and update range or filter registers. IRQ handling reads interrupt flags and polls the IIO trigger on data-ready.

## Dependencies
The core depends on regmap, regulators, IIO buffer/triggered-buffer APIs, IIO sysfs, PM helpers, mutex cleanup helpers, and `bma220.h`. It abstracts I2C/SPI differences through exported regmap configs.

## Integration points
I2C and SPI wrappers call `bma220_common_probe()` with their regmap and IRQ. Userspace sees accel raw/scale/low-pass attributes, available values, debugfs register access, and buffered samples when an IRQ is available. PM suspend/resume calls `bma220_power()`.

## Risks
Power and reset are controlled by register reads with expected return values, so regmap bus semantics must be exact. The I2C regmap uses `reg_shift = -1` to normalize the datasheet's shifted I2C map; a bad setting breaks all accesses. Triggered buffering only supports the full XYZ scan mask. The chip ID mismatch logs info rather than failing probe.

## Test/build signals
Build signals include exported namespace symbols and regmap config compatibility. Runtime signals include regulator enable, chip ID read, successful power/reset reads, scale/filter sysfs read/write, IRQ trigger polling on DRDY, and suspend/resume power transitions.
