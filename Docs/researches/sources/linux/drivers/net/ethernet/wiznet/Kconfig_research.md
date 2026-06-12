# Research: sources/linux/drivers/net/ethernet/wiznet/Kconfig

## Purpose
This Kconfig file defines the WIZnet Ethernet driver menu, build symbols, bus-mode choice, and SPI-specific option for W5100-family chips.

## Important APIs/Data Structures
- Vendor gate: `NET_VENDOR_WIZNET`.
- Driver symbols: `WIZNET_W5100`, `WIZNET_W5300`, and `WIZNET_W5100_SPI`.
- Bus mode choice: `WIZNET_BUS_DIRECT`, `WIZNET_BUS_INDIRECT`, and `WIZNET_BUS_ANY`.

## Control Flow
Kconfig first gates all WIZnet prompts behind `NET_VENDOR_WIZNET`. Users can enable W5100 and/or W5300 support, then choose a compile-time bus mode or allow runtime bus selection. SPI support appears only when W5100 is enabled, `WIZNET_BUS_ANY` is selected, and SPI support is available.

## Dependencies
- `HAS_IOMEM` for memory-mapped WIZnet devices.
- `SPI` for the W5100/W5200/W5500 SPI transport.
- Kernel Kconfig choice semantics.

## Integration Points
- Feeds `wiznet/Makefile` object selection.
- Bus mode symbols control conditional code in `w5100.c` and `w5300.c`.
- `WIZNET_W5100_SPI` adds a transport module that calls the shared `w5100_probe()` API.

## Risks
- Compile-time direct/indirect mode removes runtime selection paths; mismatched platform wiring can break hardware access.
- SPI mode is only selectable with runtime bus mode, so config combinations must match the transport design.

## Test/Build Signals
- Expected modules are `w5100`, `w5100-spi`, and `w5300` when their symbols are selected as modules.
- Kconfig dependency testing should cover direct, indirect, and runtime bus modes.
