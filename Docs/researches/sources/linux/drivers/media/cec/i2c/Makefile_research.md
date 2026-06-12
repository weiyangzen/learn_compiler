# Research: sources/linux/drivers/media/cec/i2c/Makefile

## Purpose
This Makefile maps I2C CEC Kconfig symbols to driver objects.

## Important APIs/Data Structures
It builds `ch7322.o` for `CONFIG_CEC_CH7322` and `tda9950.o` for `CONFIG_CEC_NXP_TDA9950`.

## Control Flow
kbuild visits this directory from the CEC parent Makefile and conditionally compiles each driver according to its selected symbol.

## Dependencies
The file depends on the I2C CEC Kconfig symbols and on the source files providing matching module driver definitions.

## Integration Points
It is the build bridge from `drivers/media/cec/i2c/Kconfig` to the actual CH7322 and TDA9950 drivers.

## Risks
Adding or renaming an I2C CEC driver requires keeping this object list and Kconfig in sync. A missing object entry would make a visible Kconfig option produce no driver.

## Test/Build Signals
Selecting `CEC_CH7322` should compile `ch7322.o`; selecting `CEC_NXP_TDA9950` should compile `tda9950.o`. Disabling each symbol should omit the corresponding object.
