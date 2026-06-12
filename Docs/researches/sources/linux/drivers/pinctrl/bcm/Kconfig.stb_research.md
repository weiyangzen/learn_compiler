# Research: sources/linux/drivers/pinctrl/bcm/Kconfig.stb

## Purpose

This file adds a Broadcom STB-specific pinctrl configuration option under the `PINCTRL_BRCMSTB` guard. It is included from the main Broadcom pinctrl Kconfig file.

## Important APIs/data structures

- `if PINCTRL_BRCMSTB` gates the contents so the option is only available when the base Broadcom STB pinctrl driver is enabled.
- `config PINCTRL_BCM2712` is a tristate option labelled "BCM2712 SoC pin controller driver".
- The help text identifies the driver as support for the BCM2712 integrated pin controller, commonly found on Raspberry Pi 5.

## Control flow

The main `Kconfig` file sources this file after defining `PINCTRL_BRCMSTB`. If `PINCTRL_BRCMSTB` is enabled or visible, `PINCTRL_BCM2712` becomes available as a dependent option. The Broadcom pinctrl `Makefile` later maps `CONFIG_PINCTRL_BCM2712` to the BCM2712-specific object.

## Dependencies

The only explicit dependency is the surrounding `PINCTRL_BRCMSTB` condition. This file relies on the main Broadcom Kconfig file to define that base symbol and on the Broadcom pinctrl `Makefile` to consume `CONFIG_PINCTRL_BCM2712`.

## Integration points

This file integrates with `sources/linux/drivers/pinctrl/bcm/Kconfig` through the `source` directive and with `sources/linux/drivers/pinctrl/bcm/Makefile` through `obj-$(CONFIG_PINCTRL_BCM2712)`.

## Risks

Because the option is only guarded by `PINCTRL_BRCMSTB`, any missing lower-level dependencies must be inherited correctly from the base STB option. If the source directive is moved or removed from the main Kconfig file, BCM2712 support disappears from the configuration menu.

## Test/build signals

Configuration checks should verify that `PINCTRL_BCM2712` is visible only when `PINCTRL_BRCMSTB` is enabled. Build checks should confirm that enabling it produces `pinctrl-brcmstb-bcm2712.o` through the Broadcom pinctrl `Makefile`.
