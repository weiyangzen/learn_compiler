# Research: sources/linux/drivers/iio/pressure/mpl115_i2c.c

## Purpose
This file provides the I2C/SMBus transport for MPL115A2 sensors and delegates all sensor logic to the shared MPL115 core.

## Important APIs/Data Structures
`mpl115_i2c_ops` implements `init`, `read`, and `write` for the core. Reads use `i2c_smbus_read_word_swapped()` and writes use `i2c_smbus_write_byte_data()`. Probe uses `i2c_check_functionality()` and `i2c_client_get_device_id()`.

## Control Flow
The driver binds to I2C id `mpl115`. Probe checks `I2C_FUNC_SMBUS_WORD_DATA`, then calls `mpl115_probe(&client->dev, id->name, &mpl115_i2c_ops)`. After that, the shared core controls IIO setup and data acquisition.

## Dependencies
It depends on the I2C SMBus API, module helpers, and `mpl115.h`. Runtime PM ops are supplied by the common core through `pm_ptr(&mpl115_dev_pm_ops)`.

## Integration Points
The wrapper imports namespace `IIO_MPL115`. Its bus operations are the only I2C-specific integration point used by the core, and the user-visible device name comes from the I2C id table.

## Risks
The functionality check does not explicitly include byte data writes even though writes use `i2c_smbus_write_byte_data()`. Correct byte-swapped word reads are essential because calibration and ADC values are interpreted directly by the core.

## Test/Build Signals
Enable the MPL115 I2C module and verify it links with the common core. Runtime tests should include probe on an adapter with required SMBus support and pressure/temperature reads that exercise conversion writes and swapped-word register reads.

