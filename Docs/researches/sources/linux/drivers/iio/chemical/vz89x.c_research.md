# Research: sources/linux/drivers/iio/chemical/vz89x.c

## Purpose
This driver supports SGX Sensortech MiCS VZ89X and VZ89TE VOC sensors. It exposes CO2-equivalent, VOC, short VOC where applicable, and resistance readings through direct IIO channels.

## Important APIs/Data Structures
`struct vz89x_data` stores the I2C client, chip descriptor, mutex, selected transfer function, cache validity, last-update time, and measurement buffer. `struct vz89x_chip_data` selects validation, channel layout, command, read size, and write size. The main read path is `vz89x_read_raw()`, backed by `vz89x_get_measurement()` and `vz89x_get_resistance_reading()`.

## Control Flow
Probe allocates an IIO device, chooses raw I2C or SMBus transfer support, selects chip data from OF/I2C match data, initializes cache timing, and registers the device. Reads refresh measurement data at most once per second, validate it using the chip-specific rule, then decode concentration bytes or 24-bit resistance in chip-specific endianness.

## Dependencies
It depends on I2C/SMBus, mutexes, jiffies timing, IIO core/sysfs, endian helpers, and OF/I2C matching.

## Integration Points
Supported compatibles are `sgx,vz89x` and `sgx,vz89te`; I2C IDs mirror those names. Common scale constants are exposed as IIO const attributes for CO2 and VOC concentration.

## Risks
The validity helpers are easy to misread: they return values that cause `-EAGAIN` when the sample is invalid. Reads within one second reuse cached validity/data. Raw I2C transfer returns the raw `i2c_transfer()` count on partial transfer instead of normalizing all non-2 counts to `-EIO`.

## Test/Build Signals
Build requires I2C and IIO. Runtime signals include correct transfer path selection, valid sample caching across one-second intervals, CO2/VOC/resistance reads for both chip variants, scale/offset attributes, and `-EAGAIN` behavior during invalid mid-update samples.
