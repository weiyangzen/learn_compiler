# Research: sources/linux/drivers/net/wireless/st/cw1200/Kconfig

## Purpose
This file defines the build-time configuration symbols for the ST-Ericsson CW1100/CW1200 wireless driver core and its SDIO and SPI bus frontends.

## Important APIs/data structures
`CW1200` is a tristate core symbol depending on `MAC80211` and `CFG80211`. `CW1200_WLAN_SDIO` is a tristate bus symbol depending on `CW1200` and `MMC`. `CW1200_WLAN_SPI` is a tristate bus symbol depending on `CW1200` and `SPI`.

## Control flow
When `CW1200` is enabled, Kconfig exposes separate SDIO and SPI transport options. The bus symbols are nested in `if CW1200`, so they cannot be selected independently of the common driver core.

## Dependencies
The core depends on the mac80211 and cfg80211 wireless stacks. SDIO support depends on the MMC subsystem, and SPI support depends on the SPI subsystem. The help text also mentions board/platform data requirements for non-default hardware wiring.

## Integration points
The symbols drive `st/cw1200/Makefile`: `CONFIG_CW1200` builds `cw1200_core.o`, while bus symbols build `cw1200_wlan_sdio.o` or `cw1200_wlan_spi.o`.

## Risks
The SDIO help text notes default platform assumptions for Sagrad SG901-1091/1098-like designs. Other boards need platform data overrides. SPI requires appropriate board glue. Missing dependencies or platform data will compile but may fail to probe or power the hardware.

## Test/build signals
Expected signals are Kconfig visibility only when the ST vendor gate and required subsystems are enabled, and Kbuild emission of core and selected bus modules. Compile coverage should test core-only plus SDIO and SPI combinations.
