# Research: sources/linux/drivers/iio/common/ssp_sensors/Makefile

## Purpose
This Makefile builds the Samsung SSP sensorhub and common IIO support objects.

## Important APIs/Data Structures
`sensorhub-objs := ssp_dev.o ssp_spi.o` composes the sensorhub module. `obj-$(CONFIG_IIO_SSP_SENSORHUB)` builds `sensorhub.o`, and `obj-$(CONFIG_IIO_SSP_SENSORS_COMMONS)` builds `ssp_iio.o`.

## Control Flow
kbuild links the multi-object sensorhub module when the hub config is enabled and separately builds common IIO support when selected.

## Dependencies
It depends on source files in the SSP directory and the Kconfig symbols from `ssp_sensors/Kconfig`.

## Integration Points
`ssp.h` declares functions and state shared between the sensorhub transport/device code and IIO commons.

## Risks
The Makefile references `ssp_dev.c`, `ssp_spi.c`, and `ssp_iio.c`, which are not part of this work item's source list but are required for actual builds. Module composition must stay aligned with symbols and aliases in those files.

## Test/Build Signals
Build with `CONFIG_IIO_SSP_SENSORHUB` and `CONFIG_IIO_SSP_SENSORS_COMMONS` enabled and confirm the sensorhub multi-object module and `ssp_iio.o` compile.
