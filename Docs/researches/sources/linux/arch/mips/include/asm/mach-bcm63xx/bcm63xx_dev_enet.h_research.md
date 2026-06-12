# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_enet.h

## Purpose
This header defines BCM63xx platform data for on-board Ethernet MACs and integrated Ethernet switches. It captures PHY topology, MAC addresses, pause/duplex policy, DMA channel configuration, optional switch-port metadata, and registration entry points.

## Important APIs/Data Structures
The main data structures are `struct bcm63xx_enet_platform_data`, `struct bcm63xx_enetsw_port`, and `struct bcm63xx_enetsw_platform_data`. The primary APIs are `bcm63xx_enet_register()`, `bcm63xx_enetsw_register()`, and `bcm63xx_enetdmacreg()`. The enum `bcm63xx_regs_enetdmac` defines logical per-channel DMA register roles.

## Control Flow
Board code fills the appropriate platform data and registers either a simple Ethernet MAC or the integrated switch. Driver probe then uses PHY settings or forced-link policy, configures DMA channels according to the masks and register geometry, and optionally invokes `mii_config()` for board-specific PHY bus handling.

## Dependencies
The header includes Ethernet constants, `linux/init.h`, and `bcm63xx_regs.h`. It also relies on `struct net_device` in the `mii_config()` callback signature even though that type is not included directly here.

## Integration Points
It integrates board setup, PHY wiring, DMA-engine layout, and switch-port exposure with the BCM63xx Ethernet drivers. The inline `bcm63xx_enetdmacreg()` accessor also ties the network stack to the per-CPU DMA register offset table provided elsewhere.

## Risks
This is a dense platform-data contract with many mutually dependent fields. Wrong combinations of PHY flags, forced link parameters, DMA channel masks, or descriptor geometry will likely fail only at runtime. The switch-port array also assumes board code marks `used` entries accurately.

## Test/Build Signals
Build signals include visibility of network and register definitions. Runtime signals are correct MAC address assignment, link establishment, switch port naming, proper PHY interrupt behavior, and working RX/TX DMA across the configured channels.
