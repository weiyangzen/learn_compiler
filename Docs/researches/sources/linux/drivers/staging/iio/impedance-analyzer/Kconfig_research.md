# Research: sources/linux/drivers/staging/iio/impedance-analyzer/Kconfig

## Purpose
This file defines configuration for staging IIO impedance converter/network analyzer drivers.

## Important APIs/Data Structures
`config AD5933` is a tristate option for AD5933/AD5934 support. It depends on I2C and selects `IIO_BUFFER` and `IIO_KFIFO_BUF`.

## Control Flow
Selecting `AD5933` causes the local Makefile to build `ad5933.o` and ensures buffered IIO infrastructure is enabled for sweep data capture.

## Dependencies
The direct dependency is I2C, with selected dependencies for IIO buffered operation.

## Integration Points
The option integrates the AD5933/AD5934 network analyzer driver into the staging IIO menu.

## Risks
Because the driver needs buffers, disabling buffer support elsewhere is overridden by the `select` statements. It remains bus-specific to I2C.

## Test/Build Signals
Signals include the AD5933 option appearing under network analyzer drivers and `ad5933.o` building with IIO kfifo buffer support.
