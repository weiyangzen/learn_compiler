# Research: sources/linux/include/net/dsa.h

## Purpose
`dsa.h` defines the main Distributed Switch Architecture driver API for switch chips, ports, tagging protocols, switch trees, bridge/VLAN/FDB/MDB offload, PHYLINK, devlink, TC, PTP, DCB, LAG, HSR, MRP, and helper traversal.

## Important APIs/data structures
Key types include `enum dsa_tag_protocol`, `struct dsa_device_ops`, `dsa_lag`, `dsa_switch_tree`, `dsa_port`, `dsa_link`, `dsa_db`, `dsa_mac_addr`, `dsa_vlan`, `dsa_switch`, and the large `struct dsa_switch_ops` callback table. Public helpers include port type tests, tree/switch iteration macros, routing/upstream helpers, bridge/LAG helpers, devlink wrappers, `netdev_uses_dsa`, `dsa_tag_generic_flow_dissect`, registration/shutdown/suspend APIs, and HSR validation helpers.

## Control flow
Switch drivers populate `dsa_switch` and `dsa_switch_ops`, register the switch, and DSA core builds switch trees and ports. Packet data paths use tag protocol `xmit`/`rcv` operations. Control paths dispatch bridge, VLAN, FDB/MDB, TC, PHY, PTP, devlink, DCB, LAG, HSR, and MRP operations through the callback table. Inline helpers map logical ports to CPU/upstream/routing ports and determine offloaded bridge/LAG relationships.

## Dependencies
The header depends on netdevice, ethtool, PHY/PHYLINK, device tree, switchdev, devlink, flow offload, notifier, workqueue, and timestamping types. Some helpers compile behavior conditionally on `CONFIG_NET_DSA` and `CONFIG_PM_SLEEP`.

## Integration points
DSA integrates switch hardware with Linux netdevices, bridge/switchdev offload, devlink management, traffic control, PHYLINK link management, hardware timestamping, and DCB priority handling.

## Risks
The structure contains non-atomic bitfields that must be updated only during probe or under `rtnl_lock`. The callback table is broad, so partial driver implementations need careful fallback behavior. Routing/upstream helpers assume valid tree/port topology. Tag protocols can affect flow dissection and conduit promiscuity requirements.

## Test/build signals
Build signals include `CONFIG_NET_DSA`, PM sleep builds, and DSA switch drivers. Runtime validation should cover switch registration, user port netdevices, tag xmit/receive, bridge/VLAN/FDB offload, LAG/HSR, devlink resources, PHYLINK state, and suspend/resume.
