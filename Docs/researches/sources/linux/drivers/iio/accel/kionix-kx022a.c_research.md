# Research: sources/linux/drivers/iio/accel/kionix-kx022a.c

## Purpose

This is the shared IIO core for ROHM/Kionix KX022A, KX132, KX134, KX132ACR-LBZ, and KX134ACR-LBZ accelerometers. It implements chip-specific regmap access tables, direct raw reads, scale and ODR control, data-ready triggers, hardware FIFO buffering, IRQ handling, regulator setup, mount matrix support, and IIO registration.

## Important APIs/Data Structures

The exported symbols are the five `struct kx022a_chip_info` instances and `kx022a_probe_internal()` in namespace `IIO_KX022A`. `struct kx022a_data` stores regmap, chip info, trigger, device, mount matrix, IRQ configuration, state flags, ODR period, mutex, watermark, FIFO buffer, and scan buffers. Chip-info structures abstract register addresses, IDs, scale tables, FIFO lengths, buffer masks, and FIFO status readers.

## Control Flow

`kx022a_probe_internal()` retrieves the dev regmap, enables regulators, reads WHO_AM_I, resolves INT1/INT2 IRQ routing, initializes IIO metadata, reads mount matrix, turns the sensor off, resets/configures it, turns it on, installs triggered-buffer support, allocates/registers a data-ready trigger, requests a threaded IRQ, and registers the IIO device. Direct reads claim direct mode and read axis output. Writes to scale/ODR turn the sensor off, update registers, and turn it back on. FIFO enable allocates a buffer, programs watermark, enables FIFO and WMI interrupt, and flushes samples on IRQ or userspace flush.

## Dependencies

The file depends on regmap with cache/access tables, regulators, fwnode IRQs, IIO triggers/buffers/sysfs, mutex cleanup guards, time helpers, and bus wrappers that create the regmap.

## Integration Points

I2C and SPI wrappers pass chip-info pointers. Userspace sees accel channels with mount matrix, scale and sample-frequency lists, direct reads, a data-ready trigger, and hardware FIFO attributes. IRQ handling serves both trigger polling and FIFO flushing.

## Risks

FIFO timestamping depends on IRQ timing and stored ODR fallback for the first batch. The code forbids data-ready trigger changes while FIFO is enabled to avoid conflicting interrupt usage. FIFO buffer allocation/free happens during enable/disable and must stay paired. Chip variants share abstractions but differ in register maps and FIFO status encodings.

## Test/Build Signals

Build with I2C/SPI wrappers and IIO buffer/trigger support. Runtime checks include regulator enable, WHO_AM_I reads for each variant, reset polling, raw reads, scale/ODR writes, INT1/INT2 routing, triggered buffer capture, FIFO watermark flush and userspace flush, suspend-like remove cleanup, and mount matrix exposure.
