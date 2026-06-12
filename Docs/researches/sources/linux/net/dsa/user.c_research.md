# Research: sources/linux/net/dsa/user.c

## Purpose
This file implements DSA user netdevice handling. It creates and destroys per-port user interfaces, drives transmit through selected taggers, manages PHY/phylink, MTU, VLAN filtering, address synchronization, ethtool/DCB/netpoll/TC operations, and handles netdevice and switchdev notifier integration.

## Important APIs/Data Structures
- Work structs `dsa_switchdev_event_work` and `dsa_standalone_event_work` defer FDB/MDB and standalone host address programming.
- `struct dsa_user_priv` comes from `user.h` and stores the hot-path tagger xmit callback, GRO cells, DSA port pointer, optional netpoll state, and matchall TC entries.
- Netdevice ops are collected in `dsa_user_netdev_ops`; ethtool ops in `dsa_user_ethtool_ops`; optional DCB ops in `dsa_user_dcbnl_ops`.
- Public functions include `dsa_user_create()`, `dsa_user_destroy()`, `dsa_user_setup_tagger()`, `dsa_user_change_mtu()`, `dsa_user_change_conduit()`, `dsa_user_manage_vlan_filtering()`, notifier register/unregister functions, and host address sync helpers.

## Control Flow
- Creation allocates a netdev, assigns DSA/ethtool/DCB/netdev ops, initializes private state and GRO cells, sets up tagger headroom/tailroom/features, connects phylink/PHY, adjusts MTU, registers the netdev, initializes DCB state, and links it as an upper of the conduit.
- TX accounting clears skb control block, handles TX timestamping, ensures writable head/tail room and padding, calls the cached tagger `.xmit`, and queues the resulting skb on the conduit or netpoll path.
- Open/close opens the conduit, installs/uninstalls host unicast addresses, and enables/disables the DSA port through runtime port callbacks.
- VLAN RX add/delete programs user and CPU-port VLANs, maintains `dp->user_vlans`, and mirrors synced unicast/multicast addresses into standalone FDB/MDB entries when filtering is supported.
- Netdevice notifiers validate and react to bridge/LAG/HSR upper changes, DSA conduit LAG membership, conduit admin/oper state, and conduit shutdown; switchdev notifiers offload attributes, FDBs, MDBs, VLANs, MRP, and host objects.

## Dependencies
- Uses many kernel networking APIs: netdevice, phylink, PHY/MDIO, rtnetlink, switchdev, tc flower/matchall, DCB, VLAN, bridge, HSR, netpoll, and selftests.
- Depends on local DSA modules through `conduit.h`, `dsa.h`, `netlink.h`, `port.h`, `switch.h`, `tag.h`, and `user.h`.
- Relies heavily on switch driver callbacks under `ds->ops` for port FDB/MDB/VLAN/MTU/TC/ethtool/DCB/timestamp operations.

## Integration Points
- Tagger integration occurs through `dsa_user_setup_tagger()`, which copies CPU tagger headroom/tailroom and `.xmit` into each user netdev.
- Switchdev integration converts bridge and foreign-device events into DSA port operations and deferred work.
- Conduit integration links user netdevs as uppers, tracks conduit state, migrates users during conduit LAG join/leave, and enforces restrictions on bridging DSA conduits.
- PHY integration creates phylink instances, connects OF PHYs or switch internal MDIO PHYs, and handles suspend/resume.

## Risks
- Error paths in creation and conduit change span registered netdevices, phylink, upper links, and MTU updates; rollback ordering is critical.
- Notifier paths run in varied contexts and often schedule work to avoid sleeping constraints; missed flushes can race with address/VLAN teardown.
- MTU changes propagate across user, CPU, conduit, and bridge peer ports; rollback must preserve old conduit and CPU-port MTU.
- VLAN filtering behavior has several hardware-mode branches, including global VLAN filtering and standalone VLAN filtering quirks.
- TC offload and DCB state maintain per-netdev lists and global mappings that must be rolled back on driver errors.

## Test/Build Signals
- Build signal is successful compilation with combinations of `CONFIG_NET_POLL_CONTROLLER` and `CONFIG_DCB`.
- Runtime tests should cover user creation/destruction, open/close, tagger feature setup, MTU rollback, bridge/LAG/HSR upper transitions, conduit LAG migration, VLAN RX add/delete, address sync, switchdev FDB/MDB/VLAN offload, TC matchall/flower, ethtool stats, DCB add/delete, suspend/resume, and notifier unregister paths.
