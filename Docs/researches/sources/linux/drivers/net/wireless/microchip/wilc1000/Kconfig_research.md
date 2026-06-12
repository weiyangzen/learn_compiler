# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/Kconfig

## Purpose
This Kconfig file defines the WILC1000 wireless driver family, bus-specific SDIO and SPI front ends, and optional out-of-band interrupt support.

## Important APIs/data structures
- `config WILC1000` is the common tristate core selected by bus drivers.
- `config WILC1000_SDIO` depends on `CFG80211`, `INET`, and `MMC`, and selects `WILC1000`.
- `config WILC1000_SPI` depends on `CFG80211`, `INET`, and `SPI`, selects `WILC1000`, `CRC7`, and `CRC_ITU_T`.
- `config WILC1000_HW_OOB_INTR` is a boolean dependent on SDIO support.

## Control flow
Users select either the SDIO or SPI transport option. That selection brings in the common WILC1000 core, and for SPI also selects checksum helpers required by the bus implementation. OOB interrupt support is available only for SDIO builds.

## Dependencies
The file depends on cfg80211 networking support and the relevant kernel bus subsystem. The core C files rely on cfg80211 and netdev APIs reflected by these dependencies.

## Integration points
The symbols here drive `wilc1000/Makefile`, which builds the common object and the selected bus transport object. Bus drivers supply hardware access operations consumed by the common cfg80211/netdev/HIF code.

## Risks
The help text says Atmel WILC1000 and Wi-Fi only; enabling the wrong bus option for board wiring will build successfully but not bind useful hardware. Missing dependency updates can cause compile failures when core code starts using additional subsystems.

## Test/build signals
Kconfig should allow module or built-in builds for SDIO/SPI. Build validation should cover `CONFIG_WILC1000_SDIO=m` and `CONFIG_WILC1000_SPI=m`, with SPI pulling CRC helpers.
