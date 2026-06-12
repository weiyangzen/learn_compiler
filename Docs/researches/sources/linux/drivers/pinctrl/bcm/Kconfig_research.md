# Research: sources/linux/drivers/pinctrl/bcm/Kconfig

## Purpose

This Kconfig file declares the build-time configuration options for Broadcom pinctrl drivers. For this work item, the most relevant entry is `PINCTRL_BCM281XX`, which enables the BCM281xx pinctrl driver implemented by `pinctrl-bcm281xx.c`.

## Important APIs/data structures

- `config PINCTRL_BCM281XX` is a boolean option labelled "Broadcom BCM281xx pinctrl driver".
- It depends on `OF` and either `ARCH_BCM_MOBILE` or `COMPILE_TEST`.
- It selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.
- It defaults to `ARCH_BCM_MOBILE`.
- The help text states support for the BCM281xx family, including BCM11130, BCM11140, BCM11351, BCM28145, and BCM28155, and notes that GPIO is provided by a separate GPIO driver.
- The file also declares other Broadcom pinctrl options and sources `drivers/pinctrl/bcm/Kconfig.stb`.

## Control flow

During kernel configuration, selecting a compatible architecture or enabling compile-test availability makes `PINCTRL_BCM281XX` visible. If enabled, it selects the pinctrl and regmap features required by the driver. The resulting config symbol is later consumed by the Broadcom pinctrl `Makefile` to compile `pinctrl-bcm281xx.o`.

## Dependencies

This file depends on the kernel Kconfig language and symbols from the broader kernel configuration, especially `OF`, architecture symbols, pinctrl feature symbols, and regmap support. Within the listed files, it connects directly to `Makefile` through `CONFIG_PINCTRL_BCM281XX` and to `pinctrl-bcm281xx.c` as the enabled implementation.

## Integration points

`source "drivers/pinctrl/bcm/Kconfig.stb"` integrates STB-specific Broadcom pinctrl options. The `PINCTRL_BCM281XX` option integrates BCM281xx support into the kernel's driver selection menu and controls whether the driver object is built.

## Risks

Incorrect dependencies can hide the driver on valid platforms or allow it to build without required pinctrl/regmap infrastructure. Because `PINCTRL_BCM281XX` is `bool`, it cannot be built as a module through this symbol. The help text says GPIO is separate, so enabling this option alone should not be expected to provide GPIO controller functionality.

## Test/build signals

Configuration tests should verify that `PINCTRL_BCM281XX=y` is selectable for `ARCH_BCM_MOBILE` and for `COMPILE_TEST` with `OF`. Build output should include `pinctrl-bcm281xx.o` when the symbol is enabled, and the selected `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `REGMAP_MMIO` dependencies should be present.
