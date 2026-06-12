# Research: sources/linux/drivers/iio/dac/ti-dac7311.c

## Purpose
This file implements a single-channel SPI IIO DAC driver for TI DAC5311, DAC6311, and DAC7311 devices. It supports 8, 10, and 12 bit raw output values, regulator-based scale reporting, and shared powerdown state.

## Important APIs and Data Structures
`struct ti_dac_spec` carries the selected resolution. `struct ti_dac_chip` stores the SPI device, vref regulator, cached raw value, powerdown state, powerdown mode, mutex, and DMA-aligned two-byte transfer buffer. The IIO interface is `ti_dac_info`, one channel from `TI_DAC_CHANNEL(0)`, and ext_info for `powerdown` and `powerdown_mode`.

## Control Flow
Probe sets SPI mode 1 and 16 bits per word, allocates and initializes the IIO device, selects the resolution from the SPI ID, enables `vref`, and registers the device. Raw writes validate value bounds and reject writes while powered down, then send the encoded command and update the cache. Powerdown writes always send a command with the selected power bits and update state on success.

## Dependencies
The driver uses SPI setup/write APIs, IIO direct mode, regulators for reference voltage, and module/SPI ID tables. It relies on `spi_get_device_id()` for the driver-data index.

## Integration Points
OF compatibles and SPI IDs cover `ti,dac5311`, `ti,dac6311`, and `ti,dac7311`. Userspace gets one output voltage channel with raw, scale, powerdown, and powerdown mode controls. The SPI driver is registered with `module_spi_driver()`.

## Risks
The powerdown mode setter only changes cached mode and does not reprogram the device if already powered down, unlike some related DAC drivers. `ti_dac_write_powerdown()` sends value zero on both powerdown and power-up command paths, so cached raw output is not restored by that path. SPI setup choices are device-specific and should not be changed without datasheet review.

## Test/Build Signals
Build requires SPI, IIO, and regulator APIs. Runtime checks include successful `spi_setup()`, regulator enable, IIO registration, raw writes within each resolution, `-EBUSY` while powered down, and scale derived from `vref`.
