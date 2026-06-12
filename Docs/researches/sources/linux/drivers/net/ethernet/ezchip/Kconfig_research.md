# Research: sources/linux/drivers/net/ethernet/ezchip/Kconfig

## Purpose
This Kconfig file defines the EZchip Ethernet vendor menu and the selectable NPS management Ethernet driver.

## Important APIs/Data Structures
- `config NET_VENDOR_EZCHIP` gates visibility of EZchip Ethernet devices and defaults to enabled.
- `config EZCHIP_NPS_MANAGEMENT_ENET` builds the EZchip NPS management Ethernet support as tristate.
- The NPS option depends on `OF_IRQ` and `HAS_IOMEM`.

## Control Flow
There is no runtime control flow. At configuration time, enabling the vendor menu exposes the NPS management Ethernet option. Selecting that option controls whether `nps_enet.o` is compiled by the matching Makefile.

## Dependencies
- Device tree IRQ support is required through `OF_IRQ`.
- Memory-mapped I/O support is required through `HAS_IOMEM`.
- The help text documents that the hardware has RX and TX completion interrupts but no DMA capability.

## Integration Points
- `drivers/net/ethernet/ezchip/Makefile` consumes `CONFIG_EZCHIP_NPS_MANAGEMENT_ENET`.
- The selected driver is `sources/linux/drivers/net/ethernet/ezchip/nps_enet.c`.
- The vendor symbol controls menu visibility rather than directly changing compiled objects.

## Risks
- Since the vendor option defaults to yes, unsupported builds may still show the device option unless architecture dependencies elsewhere filter it.
- The driver depends on device tree style resources; non-DT platforms are not represented by this config.
- No explicit PHYLIB dependency is declared because this management driver does not use PHYLIB.

## Test/Build Signals
- Kconfig coverage should include `NET_VENDOR_EZCHIP=y` with `EZCHIP_NPS_MANAGEMENT_ENET=y` and `m`.
- Build should produce `nps_enet.o` when the driver option is enabled.
- Configurations without `OF_IRQ` or `HAS_IOMEM` should not offer the NPS driver.
