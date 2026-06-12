# Research: sources/linux/drivers/clk/stm32/Makefile

## Purpose
This Makefile maps STM32MP clock Kconfig selections to the concrete STM32 clock and reset object files.

## Important APIs/Data Structures
It uses kbuild `obj-$(CONFIG_...)` rules to include the correct SoC-specific clock driver plus shared core or reset support objects.

## Control Flow
There is no runtime flow. Build-time symbol resolution determines whether `clk-stm32mp13.o`, `clk-stm32mp1.o`, `clk-stm32mp21.o`, `clk-stm32mp25.o`, `clk-stm32-core.o`, and `reset-stm32.o` are linked.

## Dependencies
The file depends on the STM32MP Kconfig symbols and on those object-producing source files existing elsewhere in the directory.

## Integration Points
This is the build glue connecting STM32MP family configuration to both clock and reset implementations. It also shows which families reuse `clk-stm32-core.o`.

## Risks
Changing one mapping here can create mismatched clock/reset feature sets for a family. Because several families share reset and core objects, omissions may compile partially but fail at link or runtime.

## Test/Build Signals
The main signals are successful object selection for each family symbol and correct linkage of shared core/reset objects in the final build products.
