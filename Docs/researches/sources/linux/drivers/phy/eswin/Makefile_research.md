# Research: sources/linux/drivers/phy/eswin/Makefile

## Purpose

This Makefile adds the ESWIN EIC7700 SATA PHY implementation to kbuild when its Kconfig option is enabled.

## Important APIs and Data Structures

- `obj-$(CONFIG_PHY_EIC7700_SATA) += phy-eic7700-sata.o` is the sole object rule.

## Control Flow

kbuild expands the rule according to `CONFIG_PHY_EIC7700_SATA`. Built-in configuration links `phy-eic7700-sata.o` into the kernel; module configuration produces a loadable module.

## Dependencies

The rule depends on the `PHY_EIC7700_SATA` Kconfig symbol and the presence of `phy-eic7700-sata.c` in the same directory.

## Integration Points

This file is the build bridge between `drivers/phy/eswin/Kconfig` and the EIC7700 SATA PHY platform driver.

## Risks

Filename or symbol mismatch is the main risk. A stale object rule would break module builds or omit the driver from the image.

## Test and Build Signals

Expected build outputs are `phy-eic7700-sata.o` for built-in builds and `phy-eic7700-sata.ko` for module builds when `CONFIG_PHY_EIC7700_SATA=m`.
