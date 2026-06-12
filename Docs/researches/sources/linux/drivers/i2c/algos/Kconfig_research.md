# Research: sources/linux/drivers/i2c/algos/Kconfig

## Purpose
This Kconfig file declares optional software I2C algorithm helper modules. These helpers provide generic transfer engines that hardware-specific adapter drivers can reuse.

## Important APIs/Data Structures
The symbols are `I2C_ALGOBIT` for bit-banged GPIO-style adapters, `I2C_ALGOPCF` for PCF8584 adapters, and `I2C_ALGOPCA` for PCA9564/PCA9665 adapters.

## Control Flow
The menu is visible only when `I2C_HELPER_AUTO` is disabled. That keeps common users from selecting low-level helper modules manually while still allowing advanced or external bus-driver configurations.

## Dependencies
This file assumes it is sourced under the top-level `if I2C` block. It has no additional per-symbol dependencies in this file; consumers are expected to select or depend on the algorithm they need.

## Integration Points
`sources/linux/drivers/i2c/algos/Makefile` consumes these symbols to build `i2c-algo-bit.o`, `i2c-algo-pcf.o`, and `i2c-algo-pca.o`. Bus drivers such as the Acorn IOC adapter integrate by filling an algorithm-specific data structure and calling an exported add-bus helper.

## Risks
Because visibility is tied to `I2C_HELPER_AUTO`, manual testing must consider both automatic and explicit helper selection. Accidentally adding prompts or dependencies here can strand out-of-tree adapters that rely on these generic algorithms.

## Test/Build Signals
Build signals are simple: each symbol should build its matching object as built-in or module. Menu visibility should be checked with `I2C_HELPER_AUTO=y` and `I2C_HELPER_AUTO=n`.
