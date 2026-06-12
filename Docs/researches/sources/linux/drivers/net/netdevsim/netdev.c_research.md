# Research: sources/linux/drivers/net/netdevsim/netdev.c

## Purpose
This file is the main netdevsim network-device implementation. It creates simulated Ethernet netdevices, forwards packets between paired simulator ports or loopback, manages NAPI receive queues and page pools, wires offload subsystems, implements VF configuration callbacks, and registers the `netdevsim` rtnl link kind.

## Important APIs/Data Structures
Public APIs are `nsim_create`, `nsim_destroy`, and `netdev_is_nsim`. The key private object is `struct netdevsim` from `netdevsim.h`, especially its `rq` receive-queue array, peer pointer, offload state, page-pool debug state, VLAN bitmaps, and PF/VF device references. `nsim_netdev_ops`, `nsim_vf_netdev_ops`, `nsim_stat_ops`, and `nsim_queue_mgmt_ops` define the driver behavior.

## Control Flow
`nsim_create` allocates a multi-queue Ethernet netdev, binds it to a devlink port, initializes ethtool state, and chooses PF or VF initialization. PF initialization creates a mock PHC, UDP tunnel offload info, receive queues, BPF, MACsec, IPsec, registers the netdevice, then initializes PSP. TX first validates IPsec, resolves loopback or peer, applies PSP simulation, selects a peer RX queue, optionally linearizes for HDS settings, forwards the skb, queues it for NAPI, and updates TX/drop stats. NAPI dequeues packets, runs generic XDP if attached, then delivers via GRO.

Open and stop create/destroy NAPI page pools and update carrier with peers. Queue-management callbacks exercise several queue reset orders through debugfs. Destroy removes debugfs files, disconnects peers, unregisters the netdevice, tears down PF offloads, validates VLAN bitmap cleanup, releases any held page-pool page, and frees the netdev.

## Dependencies
The file depends on netdevice registration, RTNL and netdev locks, NAPI, hrtimers, page pool, GRO, XDP/BPF hooks, devlink ports, mock PHC, UDP tunnel offload, MACsec, XFRM/IPsec, PSP, VLAN filtering, net shaper ops, and debugfs.

## Integration Points
`dev.c` and bus code call `nsim_create`/`nsim_destroy` for PF and VF ports. The transmit path integrates with `ipsec.c`, `psp.c`, BPF/XDP support, and peer device state. Userspace tests use debugfs files `pp_hold`, `queue_reset`, and `vlan`, plus standard netlink, ethtool, TC, XDP, VF, and devlink APIs.

## Risks
Packet forwarding uses RCU peer pointers and queue arrays, so peer disconnect and unregister ordering is critical. Queue reset intentionally explores unusual NAPI/page-pool ordering and can expose lifetime bugs. `nsim_start_xmit` always returns `NETDEV_TX_OK`, so drops must be diagnosed through stats. Held page-pool pages intentionally outlive unregister to test orphaning. VF callbacks share `nsim_dev->vfconfigs` and must validate VF bounds.

## Test/Build Signals
Useful tests create and remove PF/VF ports, open/close paired devices, pass packets through normal, loopback, XDP, PSP, and IPsec paths, restart RX queues in modes 0-3, hold/release page-pool pages, add/remove VLAN filters, configure VF attributes, and unload the module. Build signals include successful `rtnl_link_register`, netdev queue management, and optional offload feature configurations.
