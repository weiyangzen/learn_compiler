# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/Makefile

## Purpose
This Makefile declares how the MT7603/MT76x8 driver is built and which source files are linked into the `mt7603e` module/object.

## Important APIs/Data Structures
- `obj-$(CONFIG_MT7603E) += mt7603e.o` binds the Kconfig symbol to the driver object.
- `mt7603e-y` lists the component objects: bus frontends, mac80211 ops, initialization, MCU, core IRQ, DMA, MAC, EEPROM, beacon, and debugfs code.

## Control Flow
Kbuild includes this directory when the parent mt76 build descends into it. If `CONFIG_MT7603E` is enabled, the listed `.o` files are compiled and linked into `mt7603e.o` in the order declared.

## Dependencies
The Makefile depends on the top-level mt76 build selecting this subdirectory and on `CONFIG_MT7603E` from Kconfig. Individual objects depend on shared mt76 core symbols.

## Integration Points
The object list maps directly to the driver lifecycle: `pci.o`/`soc.o` create devices, `init.o` registers them, `main.o` supplies `ieee80211_ops`, and the remaining files implement runtime subsystems.

## Risks
Omitting a source from `mt7603e-y` causes unresolved symbols or missing functionality. Adding a file here without matching Kconfig dependencies can break builds for configurations lacking required subsystems.

## Test/Build Signals
Build signals include successful module and built-in builds with `CONFIG_MT7603E`. Linker output should contain one `mt7603e` object/module with all referenced mt7603 symbols resolved.
