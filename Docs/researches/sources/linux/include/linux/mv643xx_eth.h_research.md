# Research: sources/linux/include/linux/mv643xx_eth.h

## Purpose
This header describes platform data and register constants for the Marvell MV643XX Ethernet driver. It is used by board/platform code to configure shared and per-port Ethernet devices.

## Important APIs/Data Structures
- Constants such as `MV643XX_ETH_SHARED_NAME`, `MV643XX_ETH_NAME`, register offsets, and default checksum limit identify device resources.
- `struct mv643xx_eth_shared_platform_data` supplies DRAM target information and an optional transmit checksum size limit.
- `struct mv643xx_eth_platform_data` configures a port: shared parent device, port number, PHY address/node, MAC address, fixed or autonegotiated link settings, PHY interface, queue counts/sizes, and optional SRAM descriptor regions.
- PHY address helpers include `MV643XX_ETH_PHY_ADDR_DEFAULT`, `MV643XX_ETH_PHY_ADDR(x)`, and `MV643XX_ETH_PHY_NONE`.

## Control Flow
There are no functions in this header. Platform code populates these structures before device registration; the Ethernet driver consumes them during probe to map shared registers, discover PHY/link setup, size queues, and optionally use SRAM for descriptors.

## Dependencies
The header depends on `linux/mbus.h`, `linux/if_ether.h`, and `linux/phy.h`. It forward-declares `struct device_node` and references `struct platform_device`.

## Integration Points
It connects Marvell platform/board descriptions to the MV643XX Ethernet driver. It also links to PHY infrastructure through PHY addresses, device tree nodes, and `phy_interface_t`, and to mbus DRAM target setup.

## Risks
Incorrect queue counts/sizes or SRAM sizes can cause probe failures or descriptor placement problems. Bad PHY configuration can prevent link setup. MAC address override must only be used when valid, and fixed speed/duplex values must match documented constants.

## Test/Build Signals
Build coverage comes from platform code and the MV643XX Ethernet driver. Runtime signals include driver probe, PHY attachment, link negotiation/fixed link operation, packet I/O, checksum offload behavior, queue sizing, and SRAM descriptor use.
