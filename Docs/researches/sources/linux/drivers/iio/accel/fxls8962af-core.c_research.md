# Research: sources/linux/drivers/iio/accel/fxls8962af-core.c

## Purpose

This is the shared IIO core for NXP FXLS8962AF, FXLS8964AF, FXLS8967AF, and FXLS8974CF accelerometers. It handles regmap configuration, chip identification, raw accel/temp reads, scale and sample-frequency control, threshold events, FIFO buffering, IRQ setup, wakeup behavior, regulators, and PM.

## Important APIs/Data Structures

Exports are `fxls8962af_i2c_regmap_conf`, `fxls8962af_spi_regmap_conf`, `fxls8962af_core_probe()`, and `fxls8962af_pm_ops` in namespace `IIO_FXLS8962AF`. `struct fxls8962af_data` stores regmap, chip info, scan buffer, FIFO timestamp state, mount matrix, IRQ, watermark, event-enable mask, and threshold registers. `fxls_chip_info_table[]` maps WHO_AM_I IDs to names/channels.

## Control Flow

Core probe allocates the IIO device, reads mount matrix, enables `vdd`, reads WHO_AM_I, selects chip info, configures channels/info/direct mode, resets the chip, optionally sets up IRQ and kfifo buffer, enables runtime PM, installs PM cleanup, optionally enables wakeup, and registers the device. Raw reads ensure active state as needed, read output registers, and sign-extend. Configuration writes enter standby before changing scale or ODR. FIFO enable programs watermark and buffer mode; interrupt handling reads status and either flushes FIFO or reports SDCD threshold events.

## Dependencies

The file depends on regmap, PM runtime, regulator framework, IRQ APIs, IIO buffers/events/mount matrix, fwnode IRQ lookup, and NXP register semantics. I2C and SPI wrappers provide transport-specific regmap instances.

## Integration Points

Bus wrappers call `fxls8962af_core_probe()` with device, regmap, and IRQ. Userspace sees accel channels, temperature, mount matrix, scale/sample-frequency lists, threshold event controls, hardware FIFO watermark/flush, and wakeup behavior if configured.

## Risks

The FIFO transfer has an I2C erratum workaround only for FXLS8962AF; bus/chip detection must remain correct. Event interrupt reporting for Y/Z currently uses `IIO_MOD_X` in the pushed event code, which is a suspicious integration risk. Active/standby transitions are required for configuration and can interact with buffering and event enablement. FIFO timestamps are approximated from flush intervals.

## Test/Build Signals

Build with I2C/SPI wrappers and IIO buffer/event support. Runtime checks include WHO_AM_I matching for all variants, raw accel/temp reads, scale/ODR writes, threshold event config/value writes, IRQ polarity/open-drain handling, FIFO watermark interrupts and flushes, I2C erratum path, runtime PM, and wakeup suspend/resume behavior.
