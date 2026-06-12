# Research: sources/linux/drivers/iio/common/scmi_sensors/Makefile

## Purpose
This Makefile builds the SCMI-backed IIO sensor driver.

## Important APIs/Data Structures
The sole build rule is `obj-$(CONFIG_IIO_SCMI) += scmi_iio.o`.

## Control Flow
kbuild compiles `scmi_iio.o` when the `IIO_SCMI` config symbol is enabled.

## Dependencies
It depends on the Kconfig symbol and `scmi_iio.c`.

## Integration Points
The object registers an SCMI driver for sensor protocol devices and creates IIO devices for supported sensors.

## Risks
If Kconfig dependencies are incomplete, this object can be built without required SCMI/IIO symbols. The Makefile itself has no fallback or extra object composition.

## Test/Build Signals
Build with `CONFIG_IIO_SCMI=y/m` and confirm `scmi_iio.o` compiles and links.
