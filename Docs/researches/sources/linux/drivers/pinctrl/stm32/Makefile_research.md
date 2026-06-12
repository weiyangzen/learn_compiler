# Research: sources/linux/drivers/pinctrl/stm32/Makefile

## Purpose
This Makefile maps STM32 pinctrl Kconfig symbols to core, SoC-specific, and HDP object files.

## Important APIs/Data Structures
`CONFIG_PINCTRL_STM32` builds the shared `pinctrl-stm32.o`. SoC selectors build `pinctrl-stm32f429.o`, `pinctrl-stm32f469.o`, `pinctrl-stm32f746.o`, `pinctrl-stm32f769.o`, `pinctrl-stm32h743.o`, `pinctrl-stm32mp135.o`, `pinctrl-stm32mp157.o`, and `pinctrl-stm32mp257.o`. `CONFIG_PINCTRL_STM32_HDP` builds `pinctrl-stm32-hdp.o`.

## Control Flow
There is no runtime flow. Kbuild includes object files according to each `obj-$(CONFIG_...)` assignment.

## Dependencies
The mapping relies on `Kconfig` ensuring every SoC object that calls the shared STM32 core is accompanied by `pinctrl-stm32.o`. HDP is independent and does not depend on the core object in this Makefile.

## Integration Points
This file is the build bridge from Kconfig to the C drivers. SoC-specific files not listed in the work item are still referenced here as consumers of `pinctrl-stm32.h` and the shared `stm32_pctl_probe()` entry point.

## Risks
Adding or renaming an SoC-specific driver requires synchronized Kconfig and Makefile edits. A missing `obj-*` entry can leave a Kconfig option selectable but ineffective. Conversely, an object listed under a symbol that does not select the shared core can produce unresolved core references.

## Test/Build Signals
Build matrix coverage should include the shared core through each SoC selector and HDP independently. `make drivers/pinctrl/stm32/` with representative configs is the main signal for object naming and linkage correctness.
