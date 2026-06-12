# Research: sources/linux/include/linux/davinci_emac.h

## Purpose
`davinci_emac.h` defines platform data for the TI DaVinci Ethernet MAC and its MDIO bus. It is board/platform glue for older non-DT or platform-data users.

## Important APIs/data structures
`struct mdio_platform_data` carries the MDIO bus frequency. `struct emac_platform_data` carries MAC address storage, controller register and RAM offsets, hardware RAM address/size, PHY selection string, RMII enable flag, hardware version, no-BD-RAM marker, and platform interrupt enable/disable callbacks. The version enum identifies `EMAC_VERSION_1` for DM644x and `EMAC_VERSION_2` for DM646x.

## Control flow
Platform code fills these structures before registering the EMAC/MDIO platform device. The driver consumes the register offsets, memory properties, PHY selector, and optional interrupt callbacks during probe and operation.

## Dependencies
The header depends on `linux/if_ether.h` for `ETH_ALEN` and on `linux/nvmem-consumer.h`, reflecting MAC-address and nonvolatile-memory integration.

## Integration points
It integrates board files with DaVinci EMAC and MDIO drivers. The `phy_id` conventions connect the MAC to either the first PHY, a fixed forced 100/full mode, or a named MDIO bus/address tuple.

## Risks
Incorrect offsets or RAM sizing can make the driver access the wrong controller resources. The `phy_id` field uses string conventions rather than a typed representation, so empty string, NULL, and bus-address forms have distinct behavior. Optional interrupt callbacks must match board wiring.

## Test/build signals
Build signal is platform code compiling with this platform data shape. Runtime signals include successful EMAC probe, correct MAC address selection, MDIO discovery or fixed-link behavior, and working interrupts on DaVinci version 1 or version 2 hardware.
