# Research: sources/linux/drivers/media/cec/platform/stm32/Makefile

## Purpose
This Makefile builds the STM32 CEC platform driver.

## Important APIs/Data Structures
It maps `CONFIG_CEC_STM32` to `stm32-cec.o`.

## Control Flow
There is no runtime flow. Kbuild compiles and links the driver object when the configuration symbol is enabled.

## Dependencies
It depends on the STM32 CEC Kconfig symbol and the corresponding source file.

## Integration Points
It connects `stm32-cec.c` into the media CEC platform driver build.

## Risks
The risk is build disconnection if the symbol or file name is changed independently.

## Test/Build Signals
Successful production of `stm32-cec.o` with `CONFIG_CEC_STM32` enabled is the build signal.
