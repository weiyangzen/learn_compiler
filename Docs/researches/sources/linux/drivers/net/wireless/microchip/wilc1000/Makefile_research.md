# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/Makefile

## Purpose
This Makefile defines WILC1000 common driver objects and bus-specific SDIO/SPI module objects.

## Important APIs/data structures
- `wilc1000-objs` includes `cfg80211.o`, `netdev.o`, `mon.o`, `hif.o`, `wlan_cfg.o`, and `wlan.o`.
- `wilc1000-sdio-objs` includes `sdio.o`.
- `wilc1000-spi-objs` includes `spi.o`.
- Object inclusion is controlled by `CONFIG_WILC1000`, `CONFIG_WILC1000_SDIO`, and `CONFIG_WILC1000_SPI`.

## Control flow
Kbuild builds the common `wilc1000.o` aggregate when the core symbol is enabled. It additionally builds the SDIO or SPI transport aggregate when the matching bus symbol is enabled.

## Dependencies
The file depends on Kbuild and Kconfig symbols from the same directory. The common objects depend on each other through headers such as `netdev.h`, `cfg80211.h`, `hif.h`, `wlan.h`, and `wlan_cfg.h`.

## Integration points
The common object provides cfg80211/netdev/HIF logic, while bus objects provide hardware transport hooks. Both SDIO and SPI modules share the same common core.

## Risks
Adding a source file without updating `wilc1000-objs` can leave code unlinked. Splitting common and bus-specific objects requires careful symbol export boundaries because the bus modules need common initialization/cleanup entry points.

## Test/build signals
Module builds should produce `wilc1000.ko` plus `wilc1000-sdio.ko` or `wilc1000-spi.ko` depending on configuration. Link errors here usually indicate missing object list updates or missing exports.
