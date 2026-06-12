# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/Makefile

## Purpose
This Makefile declares the object composition for the MT7915 family driver. It builds the `mt7915e` module/object from core PCI, initialization, DMA, EEPROM, main, MCU, MAC, debugfs, and MMIO sources, with optional testmode, SoC, and coredump components.

## Important APIs/data structures
- `obj-$(CONFIG_MT7915E) += mt7915e.o` makes the driver conditional on Kconfig.
- `mt7915e-y` lists mandatory objects: `pci.o init.o dma.o eeprom.o main.o mcu.o mac.o debugfs.o mmio.o`.
- `mt7915e-$(CONFIG_NL80211_TESTMODE) += testmode.o` adds testmode support.
- `mt7915e-$(CONFIG_MT798X_WMAC) += soc.o` adds MT798x SoC WMAC support.
- `mt7915e-$(CONFIG_DEV_COREDUMP) += coredump.o` adds devcoredump support.

## Control flow
Kbuild expands the object list according to the selected configuration symbols. Mandatory files form one linked `mt7915e.o`; optional files are included only when their symbols are enabled.

## Dependencies
The Makefile depends on Kbuild syntax and Kconfig symbols from `Kconfig` plus `CONFIG_NL80211_TESTMODE` and `CONFIG_DEV_COREDUMP`. It assumes the mandatory source files provide all symbols needed when optional objects are absent, which is why `coredump.h` includes inline stubs for disabled devcoredump.

## Integration points
The object list directly controls whether functions in `coredump.c`, `soc.c`, and `testmode.c` are linked. It ties Kconfig selections to driver registration paths in `pci.c`, `init.c`, and common mt76/mac80211 integration.

## Risks
Missing an object from `mt7915e-y` would produce unresolved symbols or silently omit required runtime behavior. Optional object guards must match preprocessor stubs and call sites; for example, coredump calls compile with or without `coredump.o` only because `coredump.h` provides stubs.

## Test/build signals
Build signals include successful `mt7915e.o` linkage for minimal `CONFIG_MT7915E`, for testmode-enabled builds, for MT798x WMAC builds, and for devcoredump-enabled builds. `nm` or modinfo should show optional symbols only when their config is enabled.
