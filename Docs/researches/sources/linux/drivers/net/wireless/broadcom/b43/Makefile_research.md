# Research: sources/linux/drivers/net/wireless/broadcom/b43/Makefile

## Purpose
This Makefile defines the object composition of the `b43` module or built-in driver.

## Important APIs and Data Structures
The kbuild target is `b43.o`, emitted through `obj-$(CONFIG_B43) += b43.o`. The `b43-y` aggregate always includes core objects such as `main.o`, `bus.o`, `phy_common.o`, `sysfs.o`, `xmit.o`, `dma.o`, `pio.o`, `rfkill.o`, and `ppr.o`. Conditional entries add PHY-specific code, radio tables, LED support, SDIO support, and debugfs support.

## Control Flow
kbuild composes `b43.o` from unconditional and conditional object lists. `CONFIG_B43_PHY_G` adds G-PHY support including `lo.o`; N/LP/HT/LCN/AC PHY symbols add their respective PHY, table, and radio objects. `CONFIG_B43_LEDS`, `CONFIG_B43_SDIO`, and `CONFIG_B43_DEBUG` gate optional integration files.

## Dependencies
The Makefile depends on the symbols defined by `b43/Kconfig` and on the object files named in this directory. It also assumes the common core is always present when `CONFIG_B43` is enabled.

## Integration Points
This is the direct build integration point for the listed B43 source files. In this work item, `bus.o`, `dma.o`, `leds.o`, `lo.o`, and `debugfs.o` are controlled here.

## Risks
Feature code can be omitted at build time if the matching config symbol is disabled. Because `lo.o` is tied to `CONFIG_B43_PHY_G`, references to G-PHY LO APIs must also be guarded by the same effective configuration. Debugfs and LED symbols change both exported functions and header inline stubs.

## Test and Build Signals
Object-list inspection should match selected Kconfig options. A build with `CONFIG_B43_DEBUG=y` should include `debugfs.o`; with `CONFIG_B43_LEDS=y` should include `leds.o`; with `CONFIG_B43_PHY_G=y` should include `lo.o`, `phy_g.o`, `tables.o`, and `wa.o`.
