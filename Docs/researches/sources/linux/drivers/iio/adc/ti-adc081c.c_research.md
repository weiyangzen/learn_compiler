# Research: sources/linux/drivers/iio/adc/ti-adc081c.c

## Purpose
This file implements an I2C IIO driver for the TI ADC081C, ADC101C, and ADC121C single-channel ADC family. It exposes raw readings, regulator-derived scale, and a triggered buffer with timestamp support.

## Important APIs/Data Structures
- `struct adc081c` stores the I2C client, reference regulator, model bit width, and aligned scan buffer.
- `struct adcxx1c_model` binds a channel table and resolution to each chip variant.
- `adc081c_read_raw()` reads `REG_CONV_RES` through SMBus word data, masks/shifts to the model resolution, and returns scale as `vref_mV / 2^bits`.
- `adc081c_trigger_handler()` reads the conversion register and pushes the sample with a timestamp.

## Control Flow
Probe verifies SMBus word-data functionality, gets match data, allocates the IIO device, enables the `vref` regulator with devm cleanup, selects the model channel table, sets direct mode, installs the triggered buffer, and registers the device.

Direct reads and triggered reads both use `i2c_smbus_read_word_swapped()` from the conversion result register. Direct reads shift away reserved low bits for 8-bit and 10-bit devices; the triggered path pushes the raw 16-bit register image according to channel scan metadata.

## Dependencies
- Uses I2C SMBus word data, device match data across I2C/ACPI/OF tables, regulator consumer API, IIO core, and IIO triggered buffer helpers.

## Integration Points
- I2C IDs and OF compatibles select 8-, 10-, or 12-bit model data.
- ACPI match `ADC081C` maps to the 8-bit model.
- The only external supply is named `vref`.

## Risks
- The triggered handler stores the unshifted conversion register value, relying on the scan type shift to describe reserved bits.
- Scale read fails if the reference regulator cannot report voltage.
- No explicit locking protects simultaneous direct and triggered register reads beyond IIO buffer/direct-mode coordination.

## Test/Build Signals
- Build with I2C, regulator, IIO buffer, and triggered buffer support.
- Runtime tests should verify all three model resolutions, direct raw/scale sysfs reads, triggered buffer samples, and regulator failure handling.
