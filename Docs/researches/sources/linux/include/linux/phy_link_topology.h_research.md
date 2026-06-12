# Research: sources/linux/include/linux/phy_link_topology.h

## Purpose
`phy_link_topology.h` defines a per-netdevice topology list for PHYs that participate in a link path, including chained PHYs and SFP-attached PHYs.

## Important APIs/Data Structures
- `struct phy_link_topology` contains an `xarray` of PHY nodes and a `next_phy_index` allocator.
- `struct phy_device_node` records upstream type, upstream netdevice or PHY, parent SFP bus, and the PHY device.
- `phy_link_topo_add_phy()` and `phy_link_topo_del_phy()` manage topology membership when `CONFIG_PHYLIB` is enabled.
- `phy_link_topo_get_phy()` looks up a PHY by userspace-visible `phyindex`.

## Control Flow
When a PHY becomes part of a netdevice link path, phylib adds it to the topology and assigns or uses an index. Consumers can retrieve it from the netdevice topology xarray by index. Removal deletes the topology entry.

## Dependencies
The header depends on `linux/ethtool.h` for `enum phy_upstream`, `linux/netdevice.h` for `struct net_device`, and xarray definitions through implementation context.

## Integration Points
It integrates phylib, SFP, ethtool userspace reporting, and netdevice link topology tracking, especially for multi-PHY chains.

## Risks
Topology indices must remain unique and stable enough for userspace operations. Disabled `CONFIG_PHYLIB` stubs silently ignore add/delete and return `NULL`, so callers must handle missing topology support.

## Test/Build Signals
Build signals include phylib-enabled and disabled network builds. Runtime signals include ethtool operations targeting individual PHY indices and correct add/remove behavior for SFP or chained PHY setups.
