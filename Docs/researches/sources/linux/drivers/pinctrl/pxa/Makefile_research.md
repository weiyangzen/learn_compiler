# Research: sources/linux/drivers/pinctrl/pxa/Makefile

## Purpose
This Makefile wires PXA pinctrl Kconfig symbols to object files. It builds the common PXA2xx implementation together with the selected SoC pin table and probe wrapper.

## Important APIs and Data Structures
The build variables are `obj-$(CONFIG_PINCTRL_PXA25X)` and `obj-$(CONFIG_PINCTRL_PXA27X)`. Each appends `pinctrl-pxa2xx.o` and the corresponding `pinctrl-pxa25x.o` or `pinctrl-pxa27x.o`.

## Control Flow
There is no runtime control flow. During kbuild evaluation, enabled symbols add object files to the directory's build list.

## Dependencies
The file depends on Kconfig symbols defined in `pxa/Kconfig` and on the source files exporting/using `pxa2xx_pinctrl_init()`.

## Integration Points
It integrates the shared PXA2xx pinctrl core with per-SoC drivers. The SoC objects call into the shared object, so they must be built together.

## Risks
If both PXA25x and PXA27x are enabled, `pinctrl-pxa2xx.o` appears in both object lists. The surrounding kbuild behavior must avoid duplicate inclusion or the Makefile may need consolidation into a composite object pattern.

## Test and Build Signals
Build tests should enable each symbol individually and together, both built-in and as modules where supported. A clean link with exactly one shared implementation is the important signal.
