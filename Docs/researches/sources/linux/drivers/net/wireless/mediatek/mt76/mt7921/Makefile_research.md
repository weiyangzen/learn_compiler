# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/Makefile

## Purpose
This Makefile maps MT7921 Kconfig symbols to kernel objects and separates shared core code from PCIe, SDIO, and USB bus-specific modules.

## Important APIs/data structures
The object targets are `mt7921-common.o`, `mt7921e.o`, `mt7921s.o`, and `mt7921u.o`. The common object is built from `mac.o`, `mcu.o`, `main.o`, `init.o`, and `debugfs.o`, with `testmode.o` added when `CONFIG_NL80211_TESTMODE` is enabled. PCIe uses `pci.o`, `pci_mac.o`, and `pci_mcu.o`; SDIO uses `sdio.o`, `sdio_mac.o`, and `sdio_mcu.o`; USB uses `usb.o`.

## Control flow
There is no runtime control flow. Kbuild expands `obj-$(CONFIG_...)` and `target-y` variables to compile and link the selected module parts.

## Dependencies
This file depends on symbols from `Kconfig` and on the existence of sibling source files. It also assumes common code exports functions used by bus-specific objects and that bus-specific objects provide HIF hooks referenced through `struct mt792x_hif_ops`.

## Integration points
The object split mirrors code ownership: `main.c`, `mac.c`, `mcu.c`, `init.c`, and `debugfs.c` define mac80211/firmware/core behavior; bus modules provide probe, reset, DMA/transport, and MCU send plumbing. Optional testmode integration is compile-time gated.

## Risks
Adding a function to the wrong object group can break one bus while passing another. Missing an object in the common group can produce link failures only for specific configurations. Optional `testmode.o` must not be referenced unconditionally when `CONFIG_NL80211_TESTMODE` is off.

## Test/build signals
Build each bus target independently and together: `CONFIG_MT7921E`, `CONFIG_MT7921S`, and `CONFIG_MT7921U`, with and without `CONFIG_NL80211_TESTMODE`. Link success is the primary signal.
