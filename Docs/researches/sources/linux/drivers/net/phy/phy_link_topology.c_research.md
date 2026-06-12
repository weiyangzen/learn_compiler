# Research: sources/linux/drivers/net/phy/phy_link_topology.c

## Purpose
`phy_link_topology.c` tracks all PHY devices associated with a netdev, including directly attached PHYs and downstream PHYs such as SFP module PHYs. It allocates a per-netdev topology object and stores PHY nodes in an xarray indexed by stable PHY indices.

## Important APIs/Data Structures
- `struct phy_link_topology`: contains the `phys` xarray and `next_phy_index` allocator cursor.
- `struct phy_device_node`: stores a PHY pointer, upstream type, upstream MAC or PHY pointer, and optional parent SFP bus.
- `struct phy_device`: contributes `phyindex` and SFP state.
- Public APIs are `phy_link_topo_add_phy()` and `phy_link_topo_del_phy()`.
- `enum phy_upstream` selects whether the upstream endpoint is a MAC (`PHY_UPSTREAM_MAC`) or another PHY (`PHY_UPSTREAM_PHY`).

## Control Flow
`phy_link_topo_add_phy()` lazily allocates `dev->link_topo` if needed. It allocates a `phy_device_node`, stores the PHY, records upstream information based on `enum phy_upstream`, captures the parent SFP bus for PHYs located on SFP modules, and inserts the node into the topology xarray. If `phy->phyindex` already exists, insertion tries to reuse it; otherwise `xa_alloc_cyclic()` assigns a new one starting at index 1.

`phy_link_topo_del_phy()` erases the node at `phy->phyindex` and frees it. It intentionally leaves `phy->phyindex` unchanged so a PHY that is removed and re-added can receive the same index.

## Dependencies
- Linux xarray allocator.
- Netdevice and PHY structures from the networking stack.
- SFP helper `phy_on_sfp()`.
- `rtnetlink.h` is included because callers are expected to operate under networking lifecycle constraints, though this file does not take RTNL itself.

## Integration Points
- `phy_device.c` adds the primary attached PHY in `phy_attach_direct()` and deletes it in `phy_detach()`.
- SFP upstream callbacks in `phy_device.c` add and delete module PHYs under the same netdev topology.
- Ettool or netlink code outside this file can use `dev->link_topo` to enumerate PHYs and their upstream relationships.

## Risks
- The topology object is allocated but this file has no corresponding free routine for `dev->link_topo`; lifetime must be handled by the netdev owner or surrounding subsystem.
- `phy_link_topo_del_phy()` assumes `phy->phyindex` identifies the inserted node; stale or duplicate indices could erase the wrong entry.
- Reusing `phyindex` improves stability but `xa_insert()` can fail if the index is still occupied.
- Invalid upstream enum values free the node and return `-EINVAL`, so callers must pass the correct upstream pointer type.

## Test/Build Signals
- Build requires xarray and PHY link topology definitions.
- Runtime signals are mainly observable through topology enumeration and stable `phyindex` values.
- Good tests add/remove primary MAC PHYs, add/remove SFP module PHYs downstream of another PHY, re-add a PHY with an existing index, and exercise insertion failures or invalid upstream types.
