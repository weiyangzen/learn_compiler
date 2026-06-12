# Research: sources/linux/drivers/media/cec/platform/cec-gpio/Makefile

## Purpose
This Makefile builds the generic GPIO-based CEC platform driver.

## Important APIs/Data Structures
It maps `CONFIG_CEC_GPIO` to `cec-gpio.o`.

## Control Flow
kbuild compiles `cec-gpio.c` only when the `CEC_GPIO` Kconfig option is enabled.

## Dependencies
The file depends on `CONFIG_CEC_GPIO`, which selects the CEC core, pin engine, notifier, and GPIOLIB in platform Kconfig.

## Integration Points
It is reached from `drivers/media/cec/platform/Makefile` through the `cec-gpio/` subdirectory and produces the object implementing the GPIO pin ops.

## Risks
If Kconfig selects are changed without this Makefile, the object may compile without required CEC pin/notifier symbols or fail to build when selected.

## Test/Build Signals
Enabling `CEC_GPIO` should compile `cec-gpio.o`; disabling it should omit the object even if the parent platform directory is visited.
