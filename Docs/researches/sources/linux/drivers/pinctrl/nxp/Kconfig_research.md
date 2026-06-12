# Research: sources/linux/drivers/pinctrl/nxp/Kconfig

## Purpose

This Kconfig file defines the NXP S32 pinctrl build options for the NXP pinctrl subdirectory. It separates the common S32 Common Chassis driver support from the concrete S32G2 SoC driver selection.

`PINCTRL_S32CC` is an internal boolean symbol for common S32 pinctrl infrastructure. `PINCTRL_S32G2` is the user-visible option, labelled "NXP S32G2 pinctrl driver", that enables pinctrl support for the S32G2 family.

## Important APIs/Data Structures

The important interface here is Kconfig symbol dependency and selection, not runtime C APIs. `PINCTRL_S32CC` depends on `ARCH_S32 && OF` and selects the generic pinctrl helpers needed by `pinctrl-s32cc.c`: `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.

`PINCTRL_S32G2` also depends on `ARCH_S32 && OF`, is visible to users, and selects `PINCTRL_S32CC`. Its help text documents that the option enables the NXP S32G2 family pinctrl driver.

## Control Flow

The configuration flow is one-way. Enabling `PINCTRL_S32G2` selects the common `PINCTRL_S32CC` support. Enabling the common symbol pulls in the generic pinctrl group/function/config helpers and MMIO regmap support. The corresponding Makefile then uses these symbols to build `pinctrl-s32cc.o` and `pinctrl-s32g2.o`.

There is no runtime control flow in this file. Its effect is realized during kernel configuration and build dependency resolution.

## Dependencies

Both symbols require `ARCH_S32` and Open Firmware support through `OF`. The common symbol selects generic pinctrl and regmap facilities rather than requiring each user-visible SoC option to duplicate those selections.

The file depends on the adjacent Makefile honoring the same symbols. The common source file and S32G2 source file are the runtime consumers of these configuration decisions.

## Integration Points

The primary integration point is the kernel configuration system. `PINCTRL_S32G2` is the entry a platform defconfig or user configuration enables for S32G2 pinctrl support. `PINCTRL_S32CC` is the shared implementation switch used by the Makefile and by any future S32 Common Chassis SoC drivers that select it.

This file integrates with `sources/linux/drivers/pinctrl/nxp/Makefile`, where `obj-$(CONFIG_PINCTRL_S32CC)` builds the common core and `obj-$(CONFIG_PINCTRL_S32G2)` builds the S32G2 data/platform driver.

## Risks

Because `PINCTRL_S32CC` is not user-visible, any SoC-specific S32 driver must remember to select it. If a future SoC option forgets this, the SoC data driver could be built without the common implementation it calls.

The dependencies require both `ARCH_S32` and `OF`. That is appropriate for the current S32G2 OF-based platform driver, but it means the driver is unavailable for non-OF builds or for compile-test coverage unless the dependency model is changed. The common symbol is `bool`, so it is built-in rather than module-oriented under this configuration.

## Test/Build Signals

Configuration checks should verify that selecting `PINCTRL_S32G2` also enables `PINCTRL_S32CC`, `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP_MMIO`. Build checks should confirm that the Makefile compiles both `pinctrl-s32cc.o` and `pinctrl-s32g2.o` when `CONFIG_PINCTRL_S32G2=y`.

Negative build signals include unresolved references to `s32_pinctrl_probe()`, `s32_pinctrl_suspend()`, or `s32_pinctrl_resume()`, which would suggest the common object was not included.
