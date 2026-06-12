# Research: sources/linux/drivers/net/wireless/ti/wl1251/Kconfig

## Purpose
This file exposes Kconfig options for the TI WL1251 mac80211 driver and its SPI and SDIO bus front ends.

## Important APIs/Data Structures
- `config WL1251`: tristate core driver, depends on `MAC80211`, selects `FW_LOADER` and `CRC7`.
- `config WL1251_SPI`: tristate SPI bus support, depends on `WL1251 && SPI_MASTER`.
- `config WL1251_SDIO`: tristate SDIO bus support, depends on `WL1251 && MMC`.

## Control Flow
Users first enable the WL1251 core driver. Bus-specific modules are then available only when their bus subsystem and the core driver are enabled. Help text defines module names: `wl1251`, `wl1251_spi`, and `wl1251_sdio`.

## Dependencies
The core depends on mac80211 and firmware loading; SPI and SDIO variants depend on their respective bus frameworks. `CRC7` is selected by the core, likely for bus/protocol support used elsewhere in the driver.

## Integration Points
- Drives `ti/wl1251/Makefile` object selection.
- Exposed through the parent TI vendor menu in `ti/Kconfig`.
- Determines whether the shared core and bus-specific glue are compiled.

## Risks
- Bus modules depend on the core symbol, so invalid modular combinations must be handled by Kconfig tristate resolution.
- Any new WL1251 bus front end needs both Kconfig and Makefile updates.

## Test/Build Signals
- Kconfig should allow `wl1251.ko` plus optional `wl1251_spi.ko` or `wl1251_sdio.ko`.
- Build failures here usually indicate missing mac80211, SPI, MMC, firmware-loader, or CRC7 dependencies.
