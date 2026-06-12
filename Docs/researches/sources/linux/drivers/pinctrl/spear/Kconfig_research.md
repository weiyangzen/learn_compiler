# Research: sources/linux/drivers/pinctrl/spear/Kconfig

## Purpose

This Kconfig file defines build-time configuration for ST Microelectronics SPEAr pinctrl and PLGPIO support.

## Important APIs/Data Structures

Symbols include base `PINCTRL_SPEAR`, SoC-family `PINCTRL_SPEAR3XX`, SoC-specific `PINCTRL_SPEAR300`, `PINCTRL_SPEAR310`, `PINCTRL_SPEAR320`, `PINCTRL_SPEAR1310`, `PINCTRL_SPEAR1340`, and `PINCTRL_SPEAR_PLGPIO`. The file is guarded by `if PLAT_SPEAR`. SoC symbols select the shared SPEAr pinctrl core, and several select PLGPIO. `PINCTRL_SPEAR_PLGPIO` depends on `GPIOLIB && PINCTRL_SPEAR` and selects `GPIOLIB_IRQCHIP`.

## Control Flow

Kconfig has no runtime flow. Symbol selection determines which objects from the SPEAr Makefile are built and which common infrastructure is enabled.

## Dependencies

The configuration depends on SPEAr platform symbols (`PLAT_SPEAR`, `ARCH_SPEAR3XX`, and machine-specific symbols) plus OF and GPIOLIB for relevant drivers.

## Integration Points

This file integrates with `sources/linux/drivers/pinctrl/spear/Makefile`. It also gates the common pinmux file, SoC-specific pinctrl files outside the listed subset, and the listed PLGPIO driver.

## Risks

Because all symbols are under `if PLAT_SPEAR`, compile-test coverage for SPEAr code is not exposed in this file. PLGPIO is selected implicitly by several SoC symbols, so build failures in `pinctrl-plgpio.c` can appear when enabling those SoC drivers.

## Test/Build Signals

Build signals include the expected object set for each SoC symbol and correct selection of `PINCTRL_SPEAR`/`PINCTRL_SPEAR_PLGPIO`. Configuration tests should verify SPEAr310/320/1310/1340 select PLGPIO while SPEAr300 does not.
