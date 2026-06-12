# Research: sources/linux/drivers/pinctrl/pxa/Kconfig

## Purpose
This Kconfig fragment defines build options for Marvell PXA2xx-family pinctrl drivers. It gates the menu to PXA architectures or compile-test builds and provides selectable drivers for PXA25x and PXA27x.

## Important APIs and Data Structures
The relevant configuration symbols are `PINCTRL_PXA`, `PINCTRL_PXA25X`, and `PINCTRL_PXA27X`. `PINCTRL_PXA` is an internal bool that selects `PINMUX`, `PINCONF`, and `GENERIC_PINCONF`; the SoC-specific options are tristate user-visible entries.

## Control Flow
Kconfig evaluation enters the block only when `ARCH_PXA || COMPILE_TEST` is true. Selecting either PXA25x or PXA27x selects the shared `PINCTRL_PXA` support. Defaults enable the matching driver when `PXA25x` or `PXA27x` platform symbols are active.

## Dependencies
The fragment depends on architecture symbols and the common pinctrl Kconfig symbols it selects. The Makefile consumes `CONFIG_PINCTRL_PXA25X` and `CONFIG_PINCTRL_PXA27X` to build the shared and SoC-specific objects.

## Integration Points
This file is sourced from the parent pinctrl Kconfig hierarchy. It connects platform configuration to `drivers/pinctrl/pxa/Makefile` and controls whether the shared PXA2xx implementation is linked.

## Risks
Because the SoC options both select the same shared object, build definitions must avoid duplicate-link problems when both are enabled. The internal `PINCTRL_PXA` has no prompt, so users rely on the SoC-specific entries.

## Test and Build Signals
Kconfig testing should cover native PXA defaults, module builds, and `COMPILE_TEST`. Expected build output is the shared `pinctrl-pxa2xx.o` plus the selected SoC-specific object.
