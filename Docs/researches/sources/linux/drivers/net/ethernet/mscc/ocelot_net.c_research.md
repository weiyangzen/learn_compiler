# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_net.c

## Purpose

This file is the main Linux networking glue for the Ocelot standalone switch driver. It connects the Ocelot switch library to netdev, ethtool, phylink, devlink, tc, switchdev, bridge, LAG, VLAN, FDB, MRP, PTP timestamping, and optional FDMA packet paths.

## Important APIs/Data Structures

- `ocelot_devlink_ops` forwards devlink shared-buffer operations to `ocelot_devlink.c`.
- `ocelot_port_netdev_ops` implements netdev operations such as open/stop/xmit, FDB, VLAN, MTU, feature changes, tc setup, and hardware timestamp get/set.
- `ocelot_ethtool_ops` exposes stats, link settings, timestamp info, and timestamp stats.
- `ocelot_netdevice_nb`, `ocelot_switchdev_nb`, and `ocelot_switchdev_blocking_nb` are notifier blocks for upper/lower netdev and switchdev events.
- `struct ocelot_port_private` wraps the public Ocelot port with Linux netdev/phylink/tc state.

## Control Flow

Port probing allocates an Ethernet netdev, initializes Ocelot port state, learns the port MAC in the MAC table, creates phylink, optionally registers FDMA NAPI on the first netdev, associates the devlink port, and registers the netdev. Release reverses netdev registration, FDMA netdev state, phylink connection, and netdev memory.

Transmit chooses FDMA when the static key is enabled, otherwise register-based injection. Both paths request PTP timestamping when needed and program the IFH rewrite operation. Netdev operations forward VLAN, FDB, stats, ioctl, MTU, and feature changes to Ocelot core helpers.

TC setup binds ingress or egress blocks and handles flower and matchall offloads. Matchall supports one action: ingress port policing or mirroring. Switchdev object/attribute handlers update VLANs, MDBs, MRP, STP, ageing, bridge flags, multicast controls, and bridge VLAN filtering. Netdevice notifiers handle bridge and LAG join/leave and LAG lower-state changes, including bridge-offload synchronization for LAG uppers.

## Dependencies

The file depends on Linux netdev, phylink, device tree, switchdev, bridge, LAG, tc, ethtool, devlink, Ocelot core helpers, `ocelot_police.h`, `ocelot_vcap.h`, and `ocelot_fdma.h`.

## Integration Points

This is the integration hub for the subset. It invokes flower parsing, port policers, MRP, PTP, FDMA, stats, devlink shared buffers, and phylink callbacks. It also exports `ocelot_port_to_netdev()` and `ocelot_netdev_to_port()` for other Ocelot modules.

## Risks

Upper-device event ordering is delicate because bridge and LAG offload state must be synchronized and unsynchronized in the right notifier phase. The source contains duplicate declarations/lines in the matchall mirror and LAG paths that would be compile risks in a normal build. Disabling `NETIF_F_HW_TC` is blocked while offloads exist, so offload counters must remain balanced. FDMA static-key routing changes the SKB ownership model between TX paths.

## Test/Build Signals

Build signals include successful compilation with netdev, phylink, switchdev, tc, devlink, FDMA, and MRP symbols. Runtime signals include port registration, link-up through phylink, bridge/LAG join and leave, VLAN/FDB/MDB programming, tc offload extack behavior, PTP timestamp ioctls, FDMA or injection TX success, and clean unregister on driver removal.
