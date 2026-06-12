# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/spi.c

## Purpose
This file implements the SPI bus binding and SPI protocol engine for WILC1000/WILC3000 wireless devices. It probes SPI devices, controls optional enable/reset GPIOs, configures the WILC SPI command/data protocol, provides register and DMA block operations to the common WILC core, and supports optional CRC7 command and CRC16 data protection.

## Important APIs/Data Structures
`struct wilc_spi` stores initialization state, CRC probing state, active CRC settings, and GPIO descriptors. Protocol descriptors such as `struct wilc_spi_cmd`, `struct wilc_spi_rsp_data`, `struct wilc_spi_read_rsp_data`, and `struct wilc_spi_special_cmd_rsp` define packed command/response layouts for single, internal, DMA, extended DMA, terminate/repeat/reset operations. The `wilc_hif_spi` table implements the common `struct wilc_hif_func` API.

## Control Flow
`wilc_bus_probe()` allocates private state, initializes cfg80211 with SPI HIF callbacks, parses GPIOs, enables the optional RTC clock, powers the chip, configures the SPI protocol, reads chip ID, registers wiphy, loads NVM MAC, powers down, and creates a station netdev. Low-level I/O routes through `wilc_spi_tx()`, `wilc_spi_rx()`, and `wilc_spi_tx_rx()`. Register access uses internal commands for clockless low addresses and single read/write for normal addresses. Block transfer uses extended DMA commands followed by data packets and final data response validation.

## Dependencies
The file depends on Linux SPI, GPIO descriptor, clock, CRC7, and CRC-ITU-T APIs. It integrates with common WILC cfg80211/netdev setup and shared WILC register definitions from `wlan.h`. Module parameters `enable_crc7` and `enable_crc16` influence both host-side command formatting and the device protocol register.

## Integration Points
The SPI driver registers with `module_spi_driver()`, matches `microchip,wilc1000` and `"wilc1000"`, and supplies HIF callbacks used by `wlan.c` for firmware download, VMM TX/RX, interrupt status, and chip wake/sleep. `wilc_spi_configure_bus_protocol()` reads and writes `WILC_SPI_PROTOCOL_OFFSET` to synchronize CRC and packet size settings with firmware/hardware.

## Risks
SPI failures trigger reset-and-retry loops; incorrect CRC detection can make all subsequent command parsing fail. Asynchronous chip power state, optional GPIO topology, and clockless register behavior are sensitive to board wiring. `wilc_spi_write()` ignores intermediate data packet responses and only validates the final response, so protocol drift can be hard to diagnose. `wilc_spi_deinit()` powers the device off, unlike SDIO deinit, affecting shared higher-level assumptions.

## Test/Build Signals
Build signals include SPI, GPIO, CRC, and WILC SPI driver configuration. Runtime validation should show selected CRC configuration, successful protocol register probing with CRC on/off as needed, valid chip ID, clean firmware download, and stable read/write traffic without repeated reset-and-retry messages or bad CRC logs.
