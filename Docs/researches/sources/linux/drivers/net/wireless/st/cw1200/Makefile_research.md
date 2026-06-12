# Research: sources/linux/drivers/net/wireless/st/cw1200/Makefile

## Purpose
This Makefile assembles CW1200 common code and optional bus frontend modules.

## Important APIs/data structures
`cw1200_core-y` includes firmware I/O, TX/RX, mac80211 glue, queueing, hardware I/O, bottom-half handling, WSM protocol, station/AP logic, scan, and debug support. `cw1200_core-$(CONFIG_PM)` adds `pm.o`. `cw1200_wlan_sdio-y` maps to `cw1200_sdio.o`, and `cw1200_wlan_spi-y` maps to `cw1200_spi.o`.

## Control flow
Kbuild first composes object lists for the named modules, then emits `cw1200_core.o` when `CONFIG_CW1200` is set. It emits SDIO and SPI bus modules according to their respective configuration symbols.

## Dependencies
The file depends on the Kconfig symbols `CONFIG_CW1200`, `CONFIG_CW1200_WLAN_SDIO`, `CONFIG_CW1200_WLAN_SPI`, and `CONFIG_PM`. Source files not in this work item, such as `txrx.o` and `wsm.o`, are part of the same build product.

## Integration points
The core module exports `cw1200_core_probe` and `cw1200_core_release` for the bus modules. The bus modules link independently and call into the shared core after hardware discovery.

## Risks
PM support is conditionally linked, so callers must match `#ifdef CONFIG_PM` declarations in headers. Removing objects from `cw1200_core-y` can break cross-file symbols referenced by the listed sources.

## Test/build signals
Build `CONFIG_CW1200=y/m` with and without `CONFIG_PM`, then with SDIO and SPI enabled. Expected outputs are `cw1200_core`, `cw1200_wlan_sdio`, and `cw1200_wlan_spi` objects or modules as configured.
