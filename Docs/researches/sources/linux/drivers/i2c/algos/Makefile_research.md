# Research: sources/linux/drivers/i2c/algos/Makefile

## Purpose
This Makefile maps algorithm Kconfig symbols to the three generic I2C algorithm implementation objects.

## Important APIs/Data Structures
`CONFIG_I2C_ALGOBIT` builds `i2c-algo-bit.o`, `CONFIG_I2C_ALGOPCF` builds `i2c-algo-pcf.o`, and `CONFIG_I2C_ALGOPCA` builds `i2c-algo-pca.o`. `CONFIG_I2C_DEBUG_ALGO` adds `-DDEBUG`.

## Control Flow
Kbuild includes an object only when the corresponding algorithm symbol is selected. Debug compilation is a directory-level flag applied to algorithm sources selected in the same build.

## Dependencies
The dependencies come from `algos/Kconfig` and from bus drivers that require these helpers. No link-order relationships are expressed beyond the object list.

## Integration Points
The compiled objects export helper algorithms and add-bus functions used by adapter drivers. For example, the bit-banging implementation exports `i2c_bit_algo`, `i2c_bit_add_bus()`, and `i2c_bit_add_numbered_bus()`.

## Risks
Renaming objects without matching Kconfig and source exports will break dependent adapter drivers. Applying `-DDEBUG` at this directory level increases log output across all selected algorithm helpers.

## Test/Build Signals
Build each of `I2C_ALGOBIT`, `I2C_ALGOPCF`, and `I2C_ALGOPCA` as built-in and module where possible. Confirm `CONFIG_I2C_DEBUG_ALGO=y` changes compilation flags for selected algorithm sources.
