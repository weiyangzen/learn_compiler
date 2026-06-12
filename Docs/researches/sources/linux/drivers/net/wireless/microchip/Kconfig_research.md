# Research: sources/linux/drivers/net/wireless/microchip/Kconfig

## Purpose
This Kconfig file introduces the Microchip wireless vendor menu and conditionally includes the WILC1000 driver configuration.

## Important APIs/data structures
- `config WLAN_VENDOR_MICROCHIP` is a boolean menu gate defaulting to `y`.
- The file sources `drivers/net/wireless/microchip/wilc1000/Kconfig` only when the vendor gate is enabled.

## Control flow
Kconfig evaluation first asks whether Microchip wireless devices should be shown. If disabled, child Microchip driver options are skipped. If enabled, the WILC1000 SDIO/SPI options become visible through the sourced Kconfig.

## Dependencies
This file depends on the broader kernel wireless Kconfig hierarchy that sources vendor Kconfig files. It has no direct C-code dependencies.

## Integration points
It integrates the WILC1000 driver family into the kernel configuration UI and controls whether the nested driver options can be selected.

## Risks
Disabling the vendor gate hides all child options without directly disabling already-selected objects in the source text. Moving the sourced path without updating this file would make WILC1000 options inaccessible.

## Test/build signals
Configuration tests should show "Microchip devices" under wireless vendors and WILC1000 options underneath when enabled. Build signals are indirect through selected `CONFIG_WILC1000_*` symbols.
