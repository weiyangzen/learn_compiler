# Research: sources/linux/drivers/net/ethernet/adi/Kconfig

## Purpose
This file defines the Analog Devices Ethernet vendor menu and the ADIN1110/ADIN2111 MAC-PHY driver option.

## Important APIs/Data Structures
- `NET_VENDOR_ADI` is a boolean vendor gate defaulting to enabled and depending on `SPI`.
- `ADIN1110` is a tristate driver option depending on `SPI && NET_SWITCHDEV`.
- `ADIN1110` selects `CRC8` and `PHYLIB`.

## Control Flow
When sourced by the top-level Ethernet Kconfig, this file exposes the ADI vendor gate on SPI-capable builds. If the vendor gate and `NET_SWITCHDEV` are available, users can enable the ADIN1110 driver, causing `adi/Makefile` to build `adin1110.o`.

## Dependencies
The explicit dependencies are SPI and NET_SWITCHDEV. CRC8 is needed for optional SPI CRC support, and PHYLIB is needed for the internal PHY management used by the driver.

## Integration Points
The file is sourced by `drivers/net/ethernet/Kconfig`. `ADIN1110` is consumed by `drivers/net/ethernet/adi/Makefile` and controls compilation of `adin1110.c`.

## Risks
The switchdev dependency means the driver is unavailable in builds without switchdev even for one-port ADIN1110 hardware. Any new required framework in the C driver must be reflected here via `depends on` or `select`.

## Test/Build Signals
Expected signals are a visible Analog Devices menu when SPI is enabled, an ADIN1110 prompt when NET_SWITCHDEV is present, and successful module or built-in build of `adin1110.o` when selected.
