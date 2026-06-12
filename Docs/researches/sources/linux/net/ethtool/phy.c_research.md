# Research: sources/linux/net/ethtool/phy.c

## Purpose
`phy.c` implements the ethtool netlink PHY GET command. It reports identity and topology information for a selected PHY attached to a netdevice.

## Important APIs/Data Structures
- `struct phy_reply_data` stores PHY index, driver name, MDIO device name, upstream type, upstream PHY index, and upstream/downstream SFP names.
- `phy_prepare_data()` resolves the PHY using `ethnl_req_get_phydev()`, looks it up in `dev->link_topo->phys`, and duplicates string fields for reply lifetime.
- `phy_reply_size()` and `phy_fill_reply()` size and emit optional and mandatory attributes.
- `phy_cleanup_data()` frees all duplicated strings.
- `ethnl_phy_request_ops` registers the per-PHY GET command.

## Control Flow
The generic dispatcher holds RTNL and parses the device/optional PHY index header. `phy_prepare_data()` rejects missing PHYs and topology nodes, stores the PHY index, duplicates the MDIO device name, optional driver name, upstream type, optional upstream PHY index, optional parent SFP name, and optional downstream SFP name. Fill emits mandatory index, name, and upstream type plus optional strings/indexes.

## Dependencies
This file depends on PHY core, PHY link topology, SFP bus naming, netdev locks from the dispatcher, and memory allocation for strings. It includes `netdev_lock.h`, although per-command locking is handled by the generic path.

## Integration Points
`netlink.c` registers PHY GET as a per-PHY dump command, so userspace can request one PHY by index or dump all PHYs in device link topologies. Other files use the same PHY index mechanism for PLCA and MSE.

## Risks
`reply_data->dev->link_topo` is assumed present before dereferencing, so callers depend on devices with PHYs having initialized topology. Optional upstream index is emitted only when nonzero, which treats index zero as absent. String allocation failures must unwind correctly; the cleanup path handles successfully stored strings.

## Test/Build Signals
Tests should cover default PHY selection, explicit PHY index, missing topology node, PHY with and without driver, upstream PHY relation, parent SFP, downstream SFP, allocation failure unwinds, and per-PHY dump iteration. Build signals include `ethnl_phy_request_ops` registration.
