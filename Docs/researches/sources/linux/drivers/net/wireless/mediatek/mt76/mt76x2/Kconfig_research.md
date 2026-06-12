# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/Kconfig

## Purpose
Kconfig definitions for MT76x2 common, PCIe, and USB driver variants.

## Important APIs/Data Structures
Defines `CONFIG_MT76x2_COMMON`, `CONFIG_MT76x2E`, and `CONFIG_MT76x2U`. The PCIe option selects common support and depends on MAC80211 plus PCI; the USB option selects common support and `MT76x02_USB` and depends on MAC80211 plus USB.

## Control Flow
Configuration flow is declarative: selecting MT76x2E or MT76x2U pulls in the common object set, and the USB variant also pulls in shared mt76x02 USB helpers. Help text describes supported chip families and module build behavior.

## Dependencies
Depends on the surrounding mt76 Kconfig tree defining `MT76x02_LIB` and `MT76x02_USB`, plus kernel MAC80211/PCI/USB symbols.

## Integration Points
Controls whether the Makefile builds `mt76x2-common.o`, `mt76x2e.o`, and/or `mt76x2u.o`. It is the user-visible build integration point for this driver family.

## Risks
Incorrect dependencies can create link failures or unavailable runtime paths. Missing `select MT76x02_USB` for USB would omit shared USB helpers; too-broad selects can build unsupported configurations.

## Test/Build Signals
Build signals are Kconfig dependency resolution and successful module compilation under `MT76x2E=m/y` and `MT76x2U=m/y`. Runtime testing requires matching PCIe or USB hardware.
