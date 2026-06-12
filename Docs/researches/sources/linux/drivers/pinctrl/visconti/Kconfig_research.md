# Research: sources/linux/drivers/pinctrl/visconti/Kconfig

## Purpose
This Kconfig file defines the configuration switches for Toshiba Visconti pinctrl support. It separates the shared Visconti pinctrl core from the TMPV7700-series SoC-specific driver.

## Important APIs/Data Structures
The important symbols are `PINCTRL_VISCONTI` and `PINCTRL_TMPV7700`. `PINCTRL_VISCONTI` is a hidden boolean selected by concrete SoC drivers and selects `PINMUX`, `GENERIC_PINCONF`, `GENERIC_PINCTRL_GROUPS`, and `GENERIC_PINMUX_FUNCTIONS`. `PINCTRL_TMPV7700` is the user-visible driver option for Toshiba Visconti TMPV7700-series pinctrl support.

## Control Flow
Kconfig resolution is declarative. Enabling `PINCTRL_TMPV7700` requires `OF` and either `ARCH_VISCONTI` or `COMPILE_TEST`. It selects `PINCTRL_VISCONTI`, which then pulls in the shared pinctrl dependencies. The default follows `ARCH_VISCONTI`.

## Dependencies
The SoC-specific option depends on device tree support and either the target architecture or compile-test builds. The shared symbol depends only on selected generic pinctrl infrastructure.

## Integration Points
The Makefile in the same directory uses these symbols to build `pinctrl-common.o` and `pinctrl-tmpv7700.o`. The dependency graph ensures the common implementation is present whenever the TMPV7700 driver is built.

## Risks
Because `PINCTRL_VISCONTI` is hidden, new Visconti SoC entries must remember to select it. Missing generic pinctrl selections would surface as compile or link failures in `pinctrl-common.c`.

## Test/Build Signals
Useful signals are `ARCH_VISCONTI=y` selecting TMPV7700 by default, and `COMPILE_TEST=y` allowing the driver to build on non-Visconti architectures. A successful build should produce both common and TMPV7700 objects when `PINCTRL_TMPV7700=y`.
