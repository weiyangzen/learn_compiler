# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/Makefile

## Purpose
This Makefile dispatches enabled RTL818x driver symbols into the PCI or USB implementation subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_RTL8180) += rtl8180/`
- `obj-$(CONFIG_RTL8187) += rtl8187/`

## Control Flow
Kbuild descends into `rtl8180/` when the PCI driver is enabled and into `rtl8187/` when the USB driver is enabled.

## Dependencies
It depends on `CONFIG_RTL8180` and `CONFIG_RTL8187` generated from `rtl818x/Kconfig`, and on each child directory having a valid Makefile.

## Integration Points
- The parent `realtek/Makefile` adds this directory for either `CONFIG_RTL8180` or `CONFIG_RTL8187`.
- The `rtl8180/Makefile` defines the concrete object list for the PCI module covered by this work item.

## Risks
- A symbol/path mismatch would prevent a selected driver from being built.
- Because the parent may add `rtl818x/` for either symbol, this file is the final split point between PCI and USB builds.

## Test/Build Signals
- Building with `CONFIG_RTL8180=m` should enter `rtl8180/`.
- Building with `CONFIG_RTL8187=m` should enter `rtl8187/`.
