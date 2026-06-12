# Research: sources/linux/drivers/staging/octeon/ethernet-mdio.c

## Purpose
Provides ethtool, MII ioctl, PHY connection, carrier logging, and common stop/link adjustment helpers for Octeon Ethernet netdevs.

## Important APIs/Data Structures
Exports `cvm_oct_ethtool_ops`, `cvm_oct_ioctl()`, `cvm_oct_note_carrier()`, `cvm_oct_adjust_link()`, `cvm_oct_common_stop()`, and `cvm_oct_phy_setup_device()`. It uses `struct phy_device`, `struct octeon_ethernet`, and `union cvmx_helper_link_info`.

## Control Flow
EtHTool reports driver info, link state, and PHY link settings; nway reset requires `CAP_NET_ADMIN`. `cvm_oct_phy_setup_device()` finds `phy-handle` or fixed-link nodes, connects via `of_phy_connect()`, starts PHY polling, or assumes carrier-on for direct MAC links. Link changes update Octeon helper link state and log carrier transitions. Stop disables GMX port enable, clears polling, disconnects PHY, and reports link down if needed.

## Dependencies
Depends on PHYLIB, OF MDIO/fixed-link helpers, netdev ethtool/ioctl APIs, and Octeon CSR/helper abstractions.

## Integration Points
Called by interface-specific open/init paths in `ethernet.c`, `ethernet-rgmii.c`, and `ethernet-sgmii.c`; exported ops are assigned in `cvm_oct_common_init()`.

## Risks
No PHY node means link is forced up, which can hide wiring/device-tree problems. `of_phy_connect()` failure returns `-EPROBE_DEFER`. Link programming must stay synchronized with interface pollers.

## Test/Build Signals
`ethtool`, MII ioctls, fixed-link registration, PHY autoneg reset, carrier transitions, and netdev close should all operate without stale PHY references.
