# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/Kconfig

## Purpose
This Kconfig file defines configuration symbols for MT76x0 common support plus USB and PCIe variants. It controls whether the common mt76x0 code is built and which bus-specific frontend is enabled.

## Important APIs/data structures
The main symbols are `MT76x0_COMMON`, `MT76x0U`, and `MT76x0E`. `MT76x0_COMMON` is a tristate internal symbol that selects `MT76x02_LIB`. `MT76x0U` selects `MT76x0_COMMON` and `MT76x02_USB` and depends on `MAC80211` and `USB`. `MT76x0E` selects `MT76x0_COMMON` and depends on `MAC80211` and `PCI`.

## Control flow
Kconfig control flow is selection based. Enabling either USB or PCIe support selects the common code. Dependency checks prevent the USB driver from being offered without USB/mac80211 and prevent the PCIe driver from being offered without PCI/mac80211.

## Dependencies
The file depends on the wider kernel Kconfig symbols `MAC80211`, `USB`, and `PCI`, plus mt76 internal symbols `MT76x02_LIB` and `MT76x02_USB`. These selections line up with object composition in the local `Makefile`.

## Integration points
The selected symbols drive the build rules in `mt76x0/Makefile`: `MT76x0_COMMON` builds `mt76x0-common.o`, `MT76x0U` builds `mt76x0u.o`, and `MT76x0E` builds `mt76x0e.o`. The help text describes MT7610U USB devices and MT7610/MT7630 PCIe devices.

## Risks
Incorrect dependencies can expose a build option without required bus or mac80211 support. Incorrect `select` usage can omit shared library code, causing link failures, or force in code that is unavailable on a target configuration. Because common support is selected by both bus variants, common code must remain bus-neutral or guard bus-specific calls.

## Test/build signals
Expected build signals are successful module or built-in builds for `CONFIG_MT76x0U=m/y`, `CONFIG_MT76x0E=m/y`, and both enabled together. Negative configuration checks should verify that the USB option is unavailable without `USB` and the PCIe option is unavailable without `PCI`.
