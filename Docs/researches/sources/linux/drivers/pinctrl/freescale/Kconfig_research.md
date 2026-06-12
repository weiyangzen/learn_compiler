# Research: sources/linux/drivers/pinctrl/freescale/Kconfig

## Purpose

This Kconfig file defines build options for Freescale/NXP pin control drivers, including the shared i.MX core, SCMI-based i.MX95-family support, SCU support, legacy i.MX1-family support, MXS support, and many SoC-specific i.MX/VF610/RT options.

## Important APIs/Data Structures

The relevant entries in this subset are `PINCTRL_IMX`, `PINCTRL_IMX_SCMI`, `PINCTRL_IMX_SCU`, `PINCTRL_IMX1_CORE`, `PINCTRL_IMX1`, `PINCTRL_IMX27`, `PINCTRL_IMX25`, `PINCTRL_IMX35`, `PINCTRL_MXS`, `PINCTRL_IMX23`, and `PINCTRL_IMX28`. These symbols select common framework capabilities such as `PINMUX`, `PINCONF`, `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP`.

## Control Flow

Kconfig has declarative dependency flow: users or SoC defaults enable a SoC symbol, that symbol selects the relevant shared core, and the Makefile includes the matching object files. Several drivers default to the matching SoC symbol and allow `COMPILE_TEST`.

## Dependencies

Most i.MX MMIO drivers depend on `OF` and either their SoC symbol or `COMPILE_TEST`. `PINCTRL_IMX_SCMI` depends on SCMI pinctrl protocol availability with `OF` and `ARCH_MXC`, or `COMPILE_TEST`. `PINCTRL_IMX_SCU` depends on `IMX_SCU` or compile-test support.

## Integration Points

This file feeds `drivers/pinctrl/freescale/Makefile`. It also determines which public pinctrl features are available to the compiled drivers through selected symbols.

## Risks

Wrong `select` relationships can cause link failures or missing generic helper fields. Bool versus tristate choices matter: some legacy drivers are built-in only, while newer i.MX8/9 and SCMI options can be modules. Compile-test coverage depends on dependencies being broad enough without enabling impossible runtime combinations.

## Test/Build Signals

Useful signals are `olddefconfig` dependency resolution, compile-test builds for each listed symbol, and link verification that selected common objects are present whenever a SoC object calls their shared probe functions.
