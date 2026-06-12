# Research: sources/linux/drivers/phy/broadcom/Makefile

## Purpose
This Makefile maps Broadcom PHY Kconfig symbols to compiled driver objects. It also defines the composite Broadcom STB USB driver object layout.

## Important APIs/Data Structures
The file uses `obj-$(CONFIG_...)` assignments for each driver object. `phy-brcm-usb-dvr-objs` combines `phy-brcm-usb.o`, `phy-brcm-usb-init.o`, and `phy-brcm-usb-init-synopsys.o` under `CONFIG_PHY_BRCM_USB`.

## Control Flow
Kbuild includes each `.o` when its corresponding symbol is enabled. For `PHY_BRCM_USB`, Kbuild links the three listed objects into the composite `phy-brcm-usb-dvr.o`.

## Dependencies
The dependencies are the Kconfig symbols from the Broadcom Kconfig file. This file assumes the listed C files remain present and that the composite STB USB helpers share internal headers.

## Integration Points
It links the report's Broadcom source files into the kernel build and connects helper-only code such as `phy-brcm-usb-init-synopsys.c` to the user-visible STB USB driver.

## Risks
Missing a helper object in `phy-brcm-usb-dvr-objs` would create unresolved symbols or missing SoC initialization. Adding a Kconfig symbol without a matching Makefile entry would silently omit the driver from builds.

## Test/Build Signals
Build signals are object generation for each enabled config and successful link of the composite `phy-brcm-usb-dvr.o` when `CONFIG_PHY_BRCM_USB` is selected.
