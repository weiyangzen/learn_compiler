# Research: sources/linux/net/bridge/br_device.c

## Purpose
`br_device.c` implements the bridge as a Linux `net_device`. It provides transmit behavior, initialization/uninitialization, open/stop, MTU/MAC changes, ethtool information, netpoll support, slave management, FDB/MDB/netlink netdev operations, and `br_dev_setup()` for bridge device allocation.

## Important APIs and Data Structures
`br_dev_xmit()` is the bridge master transmit function. It handles VLAN ingress policy, neighbor suppression, multicast snooping, FDB lookup, and flood/forward decisions for frames sent through the bridge device.

`br_netdev_ops` binds bridge operations to the netdevice core: open/stop/init/uninit/start_xmit/stats/MAC/MTU/private ioctl/add-del slave/FDB/MDB/bridge link operations/features/forward path. `br_ethtool_ops` exposes basic driver and aggregate link settings.

`nf_br_ops` is an RCU-protected hook table exported for bridge netfilter integration. `COMMON_FEATURES` defines the shared feature mask propagated into device, hardware, and VLAN feature sets.

`br_dev_setup()` initializes `struct net_bridge` state embedded in netdev private data: locks, port/FDB/frame lists, optional MRP/CFM lists, bridge IDs, STP timers, multicast state, netfilter route state, and feature flags.

## Control Flow
`br_dev_xmit()` validates the Ethernet header, clears bridge skb control state, invokes bridge netfilter transmit hook if present, accounts TX stats, strips the Ethernet header for bridge processing, runs VLAN ingress filtering, optionally suppresses ARP/ND, then chooses forwarding behavior. Broadcast frames flood, multicast frames go through multicast snooping/MDB logic when not in netpoll, known unicasts use FDB lookup and `br_forward()`, and unknown unicasts flood.

Device lifecycle starts with `br_dev_init()`, which initializes FDB/MDB hashes, VLAN state, and multicast stats with error unwinds. `br_dev_open()` updates features, starts the queue, enables STP and multicast, and joins snooper groups. `br_dev_stop()` disables STP/multicast, leaves snooper groups, and stops the queue. `br_dev_uninit()` releases multicast, VLAN, MDB, and FDB resources.

Slave operations call `br_add_if()` and `br_del_if()`. `br_fill_forward_path()` maps bridge forwarding to lower device paths using VLAN mode and FDB destination information for hardware/offload path discovery.

## Dependencies
The file depends on bridge private APIs for FDB, forwarding, VLAN, STP, multicast, MDB, netlink, ioctl, switchdev marking, and netfilter route initialization. It also depends on netdevice core, ethtool, netpoll, Ethernet helpers, RCU, skb helpers, and optional bridge netfilter.

## Integration Points
`br_dev_setup()` is used when creating bridge netdevices through netlink/ioctl paths. The netdevice core calls `br_netdev_ops`, and bridge forwarding paths call back into functions initialized here. Bridge netfilter uses the exported `nf_br_ops` hook. Other bridge files register frame handlers in `br->frame_type_list`, which is initialized here.

The transmit path integrates with `br_arp_nd_proxy.c`, multicast snooping code, FDB learning/lookup code, VLAN filtering, and switchdev forwarding/offload markers.

## Risks
`br_dev_xmit()` runs in softirq/BH-disabled contexts and relies on RCU-protected bridge data. Incorrect skb header movement, VLAN state handling, or netfilter hook behavior can corrupt forwarding decisions. Multicast and neighbor suppression paths must not leak skbs or double-free after consuming packets.

Device setup initializes many feature subsystems; missing initialization or uninit ordering can leave stale timers, hash tables, or RCU callbacks. `br_fill_forward_path()` mutates VLAN path context and can underflow or overflow VLAN stack accounting if mode handling changes incorrectly.

## Test and Build Signals
Runtime coverage should include bridge creation/deletion, open/stop, port enslave/release, traffic through bridge master, broadcast/multicast/known-unicast/unknown-unicast forwarding, VLAN filtering, multicast snooping, neighbor suppression, netfilter hook behavior, MTU/MAC updates, ethtool output, and netpoll-enabled builds. KASAN/lockdep/RCU torture are useful around teardown and transmit concurrency.
