# Research: sources/linux/drivers/pinctrl/actions/Kconfig

## Purpose
This file defines Kconfig entries for Actions Semi OWL pinctrl support and SoC-specific S500, S700, and S900 pinctrl drivers.

## Important APIs and Data Structures
`PINCTRL_OWL` is the base bool symbol for the common Actions Semi OWL pinctrl driver. It depends on `(ARCH_ACTIONS || COMPILE_TEST) && OF` and selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, and `GPIOLIB_IRQCHIP`. `PINCTRL_S500`, `PINCTRL_S700`, and `PINCTRL_S900` depend on `PINCTRL_OWL` plus ARM or ARM64/compile-test constraints.

## Control Flow
When this file is sourced by the top-level pinctrl Kconfig, enabling `PINCTRL_OWL` makes the shared Actions pinctrl core available. The SoC-specific symbols can then be enabled for the matching architecture families and pull in their individual driver objects through the Actions Makefile.

## Dependencies
The base driver needs device tree, pinmux, pinconf, generic pinconf, GPIO, and GPIO IRQ-chip infrastructure. S500 is ARM-oriented; S700 and S900 are ARM64-oriented, with compile-test alternatives.

## Integration Points
The top-level pinctrl Kconfig sources this file, and `drivers/pinctrl/actions/Makefile` consumes the four symbols. The shared OWL driver object supports the SoC-specific S500/S700/S900 objects.

## Risks
The SoC-specific entries depend on `PINCTRL_OWL`; enabling an SoC option without the shared driver is intentionally impossible. Since all symbols are bool, these drivers are built-in only when selected, not modules. Architecture dependency errors could either hide valid compile-test coverage or expose invalid native builds.

## Test and Build Signals
Build tests should cover `PINCTRL_OWL=y` alone and each SoC option with compatible ARM/ARM64 or `COMPILE_TEST` settings. Expected kbuild outputs are `pinctrl-owl.o` plus the selected SoC object.
