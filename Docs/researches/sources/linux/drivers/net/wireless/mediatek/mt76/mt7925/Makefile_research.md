# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/Makefile

## Purpose
This file maps MT7925 Kconfig symbols to kernel objects. It defines the common MT7925 object composition and bus-specific module objects.

## Important APIs and Data Structures
- `obj-$(CONFIG_MT7925_COMMON) += mt7925-common.o`
- `obj-$(CONFIG_MT7925E) += mt7925e.o`
- `obj-$(CONFIG_MT7925U) += mt7925u.o`
- `mt7925-common-y` includes `mac.o`, `mcu.o`, `regd.o`, `main.o`, `init.o`, and `debugfs.o`.
- `mt7925-common-$(CONFIG_NL80211_TESTMODE)` conditionally includes `testmode.o`.
- `mt7925e-y` includes PCIe files; `mt7925u-y` includes USB file.

## Control Flow
There is no runtime control flow. Kbuild uses the symbol values selected by Kconfig to decide which source files become linked objects.

## Dependencies
The Makefile depends on the Kbuild object aggregation convention and the symbols defined in the adjacent Kconfig. The common object depends on source files that share MT7925 core state and exported symbols with bus modules.

## Integration Points
This file integrates the MT7925 source directory with the broader mt76 build. The bus objects rely on symbols exported from `mt7925-common.o`, including core ops, firmware setup, MAC helpers, and MCU helpers.

## Risks
- Omitting a shared file from `mt7925-common-y` can produce unresolved symbols in both PCIe and USB builds.
- Adding testmode-only references outside `CONFIG_NL80211_TESTMODE` guards would break non-testmode builds.
- Bus-specific files must not be added to the common object unless they are transport-neutral.

## Test and Build Signals
Build signals are successful `MT7925E`, `MT7925U`, and combined builds with and without `CONFIG_NL80211_TESTMODE`. Linker output is the primary validation for object membership and exported symbol availability.
