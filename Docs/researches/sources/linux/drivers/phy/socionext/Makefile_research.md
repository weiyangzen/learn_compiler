# Research: sources/linux/drivers/phy/socionext/Makefile

## Purpose
This Makefile maps UniPhier PHY Kconfig symbols to the C objects built into the kernel or modules.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_PHY_UNIPHIER_USB2)`, `obj-$(CONFIG_PHY_UNIPHIER_USB3)`, `obj-$(CONFIG_PHY_UNIPHIER_PCIE)`, and `obj-$(CONFIG_PHY_UNIPHIER_AHCI)`. `CONFIG_PHY_UNIPHIER_USB3` expands to two objects: `phy-uniphier-usb3hs.o` and `phy-uniphier-usb3ss.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates each `obj-*` assignment from the active `.config`, and selected objects are compiled as built-in or modular according to the tristate value.

## Dependencies
The Makefile relies on symbols defined in the adjacent Kconfig file and on Kbuild conventions for object aggregation.

## Integration Points
It is included by the parent PHY subsystem build. The USB3 mapping is the notable integration point because one user-visible option produces the high-speed and super-speed PHY drivers together.

## Risks
The USB3 option cannot independently build only HS or SS support; any compile issue in either object breaks the combined option. Renaming C files or Kconfig symbols without updating this file would silently drop driver coverage or fail the build.

## Test/Build Signals
Expected build output should include the selected `.o` files under `drivers/phy/socionext/`. A quick signal is `make M=drivers/phy/socionext` with the relevant `CONFIG_PHY_UNIPHIER_*` values enabled.
