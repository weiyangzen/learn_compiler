# Research: sources/linux/drivers/net/wireless/marvell/Kconfig

## Purpose
This Kconfig file defines the Marvell wireless vendor menu and selects which Marvell wireless driver configuration files are visible. It gates Libertas, Libertas Thinfirm, mwifiex, and mwl8k options under `WLAN_VENDOR_MARVELL`.

## Important APIs/Data Structures
The main symbol is `WLAN_VENDOR_MARVELL`, a boolean vendor selector defaulting to yes. It sources `libertas/Kconfig`, `libertas_tf/Kconfig`, and `mwifiex/Kconfig`, and defines `MWL8K` as a tristate for Marvell 88W8xxx PCI/PCIe mac80211 devices.

## Control Flow
Kconfig control flow is conditional. If `WLAN_VENDOR_MARVELL` is disabled, the nested Marvell driver prompts are skipped. If enabled, the sourced driver Kconfig files and `MWL8K` prompt become available, with `MWL8K` depending on `MAC80211 && PCI`.

## Dependencies
The file depends on the wider wireless Kconfig hierarchy to include it. The `MWL8K` option depends on mac80211 and PCI; the sourced files define their own dependencies.

## Integration Points
This is the configuration entry point for Marvell wireless drivers. It integrates with the matching Marvell `Makefile`, whose object selections use symbols defined here and in the sourced Kconfig files.

## Risks
Changing vendor gating can hide drivers from configuration tools without changing build logic. Missing or stale `source` paths would make whole driver families unavailable. `WLAN_VENDOR_MARVELL` defaults to yes for visibility, so individual driver dependency checks must remain accurate.

## Test/Build Signals
Run Kconfig menu or defconfig generation with `WLAN_VENDOR_MARVELL=y` and `n` to verify prompts appear and disappear as expected. Build signals are `CONFIG_LIBERTAS*`, `CONFIG_MWIFIEX`, and `CONFIG_MWL8K` selecting the intended objects through the Marvell Makefile.
