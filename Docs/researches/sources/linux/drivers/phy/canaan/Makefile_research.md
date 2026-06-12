# Research: sources/linux/drivers/phy/canaan/Makefile

## Purpose

This Makefile connects the Canaan USB PHY Kconfig symbol to the corresponding object file.

## Important APIs and Data Structures

- `obj-$(CONFIG_PHY_CANAAN_USB) += phy-k230-usb.o` is the only build rule.
- The object name maps directly to `sources/linux/drivers/phy/canaan/phy-k230-usb.c`.

## Control Flow

During kbuild, `CONFIG_PHY_CANAAN_USB=y` adds `phy-k230-usb.o` to built-in objects, while `CONFIG_PHY_CANAAN_USB=m` builds it as a module. If the symbol is unset, no object from this directory is built.

## Dependencies

The Makefile depends on the `PHY_CANAAN_USB` Kconfig symbol and normal kbuild object expansion. The source file itself depends on generic PHY and OF/platform APIs selected or required by Kconfig.

## Integration Points

This file is the build integration point between `drivers/phy/canaan/Kconfig` and the Canaan K230 USB PHY implementation.

## Risks

The main risk is symbol or filename drift. If the Kconfig symbol or C filename changes without updating this rule, the driver will either disappear from builds or kbuild will fail on a missing object.

## Test and Build Signals

Build with `CONFIG_PHY_CANAAN_USB=m` should emit `phy-k230-usb.ko`. Build with `CONFIG_PHY_CANAAN_USB=y` should include `phy-k230-usb.o` in the built-in driver list for the Canaan PHY directory.
