# Research: sources/linux/drivers/net/wireless/ti/wlcore/Kconfig

## Purpose
Defines kernel configuration symbols for the shared TI wlcore WLAN driver and its SPI/SDIO bus transports.

## Important APIs and Data Structures
- `config WLCORE` is the common TI WLAN core, depends on `MAC80211`, and selects `FW_LOADER`.
- `config WLCORE_SPI` enables SPI transport, depends on `WLCORE`, `SPI_MASTER`, and `OF`, and selects `CRC7`.
- `config WLCORE_SDIO` enables SDIO transport, depends on `WLCORE` and `MMC`.

## Control Flow
Kconfig selection controls which common and transport modules are built. Hardware family drivers such as wl18xx select or depend on `WLCORE`, while board/bus configuration selects SPI or SDIO transport.

## Dependencies
- Integrates with mac80211, firmware loader, SPI, OF, MMC, and CRC7 kernel subsystems.
- Consumed by `wlcore/Makefile` for object inclusion.

## Integration Points
This file provides the common-core symbols used by lower drivers and bus modules. It allows chip-family modules to share wlcore while transports remain independently selectable.

## Risks
- Incorrect dependencies can make invalid build combinations visible or hide valid hardware configurations.
- `select FW_LOADER` is required because boot paths request firmware/config/NVS data.
- SPI selecting CRC7 is transport-specific; moving that dependency to core would overconstrain SDIO-only builds.

## Test/Build Signals
- `make menuconfig` should expose wlcore and transport options.
- Builds with `CONFIG_WLCORE`, `CONFIG_WLCORE_SPI`, and/or `CONFIG_WLCORE_SDIO` should compile the matching modules.
