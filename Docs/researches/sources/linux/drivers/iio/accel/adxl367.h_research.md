# Research: sources/linux/drivers/iio/accel/adxl367.h

## Purpose
This header defines the small public contract between the ADXL367 core driver and its bus-specific I2C/SPI wrappers.

## Important APIs/data structures
`struct adxl367_ops` currently contains one transport callback, `read_fifo()`, which reads big-endian FIFO samples into a caller-provided buffer. `adxl367_probe()` is declared as the shared probe function accepting a `device`, ops table, private context, regmap, and IRQ.

## Control flow
The header itself has no runtime flow. Bus drivers include it, implement `read_fifo()`, build a regmap appropriate for their bus, and call `adxl367_probe()`. The core later calls back into `read_fifo()` from its IRQ/FIFO path.

## Dependencies
It forward-declares `struct device` and `struct regmap` and includes `linux/types.h` for `__be16`. It intentionally avoids including IIO or bus headers so the ABI between core and transport stays small.

## Integration points
`adxl367_i2c.c` and `adxl367_spi.c` are the direct consumers. The exported probe symbol in the core uses namespace `IIO_ADXL367`, and the transport modules import that namespace.

## Risks
The contract assumes FIFO data is returned as `__be16` entries in the same layout expected by the IIO scan types. A transport implementation that reads bytes in the wrong order or reads the wrong number of entries will corrupt buffered samples. The callback has no explicit locking contract beyond the core's use.

## Test/build signals
Build success requires every transport user to provide a valid `struct adxl367_ops` and link against the exported `adxl367_probe()` symbol. Runtime validation is indirect: buffered capture and FIFO IRQ handling must work on both I2C and SPI.
