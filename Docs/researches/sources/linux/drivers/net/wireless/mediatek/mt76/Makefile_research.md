# Research: sources/linux/drivers/net/wireless/mediatek/mt76/Makefile

## Purpose

This Makefile defines the mt76 core, transport, shared-library, and chip-family build composition. It maps Kconfig symbols to composite objects and subdirectories.

## Important APIs and Data Structures

- `obj-$(CONFIG_MT76_CORE) += mt76.o` builds the mt76 core aggregate.
- `mt76-y` lists core objects: MMIO, utilities, trace, DMA, mac80211 integration, debugfs, EEPROM, TX, RX aggregation, MCU, WED, scan, and channel handling.
- Optional core additions include `npu.o`, `pci.o`, and `testmode.o`.
- Separate aggregates exist for USB, SDIO, mt76x02, Connac, MT792x, and MT792x USB support.
- Chip-family directories are included based on symbols such as `CONFIG_MT7603E`, `CONFIG_MT7915E`, `CONFIG_MT7996E`, and MT792x common symbols.

## Control Flow

Kbuild expands each `obj-*` entry according to the selected config value. Composite object variables such as `mt76-y` and `mt792x-lib-y` define which `.o` files are linked into each module or built-in object.

## Dependencies

This file depends on Kbuild composite-object syntax and the Kconfig symbols declared in `mt76/Kconfig` and child Kconfig files. Trace objects add `-I$(src)` so generated trace headers can be found.

## Integration Points

It is the build bridge between mt76 common code and chip-specific drivers. Source files researched in this group, such as `dma.c`, `agg-rx.c`, `channel.c`, and `debugfs.c`, are part of the `mt76-y` core aggregate.

## Risks

- Core object ordering can matter for generated trace includes and link-time symbol availability.
- Optional features such as NPU, PCI, and testmode must match source-level `#ifdef`/`IS_ENABLED()` paths.
- New chip families need both subdirectory object wiring and matching Kconfig sources.

## Test/Build Signals

Useful build checks include `MT76_CORE=m`, PCI-enabled builds, USB/SDIO modules, `CONFIG_NL80211_TESTMODE`, `CONFIG_MT76_NPU`, and representative chip-family selections. Missing object entries appear as unresolved symbols or absent functionality at module load.
