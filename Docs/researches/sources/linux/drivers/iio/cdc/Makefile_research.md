# Research: sources/linux/drivers/iio/cdc/Makefile

## Purpose
This Makefile maps CDC Kconfig symbols to their IIO capacitance converter driver objects.

## Important APIs/data structures
`obj-$(CONFIG_AD7150) += ad7150.o` and `obj-$(CONFIG_AD7746) += ad7746.o` are the only build mappings.

## Control flow
There is no runtime control flow. Kbuild compiles the selected driver object based on the enabled config symbol.

## Dependencies
The file depends on Kbuild `obj-*` mechanics and the adjacent Kconfig symbols.

## Integration points
It links the AD7150-family and AD7746-family source files into the kernel or modules when selected.

## Risks
If symbol names change in Kconfig without Makefile updates, the driver will not be built. Module names are derived from these object names.

## Test/build signals
Build each symbol as a module and confirm `ad7150.ko` and `ad7746.ko` are produced.
