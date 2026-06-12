# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_phy.c

## Purpose
This file connects Sunplus netdev ports to PHYLIB and mirrors PHY link state into forced RMII MAC mode bits.

## Important APIs/Data Structures
Public functions are `spl2sw_phy_connect()` and `spl2sw_phy_remove()`. The internal `spl2sw_mii_link_change()` callback uses `struct phy_device`, `struct spl2sw_mac`, and `struct spl2sw_common`.

## Control Flow
`spl2sw_phy_connect()` iterates all valid netdevs, gets each port private state, connects the `phy_node` with `of_phy_connect()`, enables asymmetric pause support, and prints attached PHY info. On link change, the callback reads `L2SW_MAC_FORCE_MODE`, sets or clears link bits for the port, updates speed, duplex, and flow-control bits based on the PHY state, writes the register, and prints PHY status. Removal disconnects each attached PHY.

## Dependencies
It depends on PHYLIB, OF MDIO, netdev private state, MMIO accessors, and Sunplus MAC force-mode bit definitions.

## Integration Points
Probe calls this after netdevs are registered and MDIO is initialized. Open/stop uses `phy_start()` and `phy_stop()` in `spl2sw_driver.c`, so the PHY connections created here must exist before interface use.

## Risks
The link callback assumes only 10/100 speed distinction, setting speed bits only for 100 Mbps. It also assumes `phydev->duplex` and `pause` map directly to one-bit per-port force fields. Partial failure in `spl2sw_phy_connect()` may leave earlier ports connected unless caller cleanup disconnects them.

## Test/Build Signals
Runtime signals include PHY attach logs, link up/down transitions, correct 10/100 speed/duplex reporting, pause negotiation, and successful disconnect on remove.
