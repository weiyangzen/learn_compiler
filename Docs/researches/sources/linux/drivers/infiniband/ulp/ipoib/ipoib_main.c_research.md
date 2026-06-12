# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_main.c

## Purpose
`ipoib_main.c` is the main IPoIB netdevice implementation. It registers the IB client, creates/removes parent netdevices for IB ports, implements netdev operations, resolves unicast paths through the SA, manages the neighbor hash, handles child-interface relationships, exposes sysfs attributes, and wires module init/exit to netlink, debugfs, and SA client registration.

## Important APIs and Data Structures
Global parameters are `ipoib_sendq_size`, `ipoib_recvq_size`, and optional `ipoib_debug_level`. Important local structures are `ipoib_path_iter`, `ipoib_ifupdown_work`, and `ipoib_walk_data`. Exported or cross-file APIs include `ipoib_open()`, `ipoib_intf_init()`, `ipoib_intf_alloc()`, `ipoib_intf_free()`, `ipoib_set_mode()`, `__path_find()`, `ipoib_mark_paths_invalid()`, `ipoib_flush_paths()`, `ipoib_neigh_get()`, `ipoib_neigh_alloc()`, `ipoib_neigh_free()`, `ipoib_del_neighs_by_gid()`, `ipoib_setup_common()`, and sysfs helpers for P_Key and umcast.

`struct ipoib_dev_priv` fields initialized here include locks, work items, multicast/path lists, child lists, device pointers, P_Key/GID/MTU state, `rn_ops`, and `rdma_netdev` client-private linkage.

## Control Flow
Open marks admin-up, opens IB resources, brings the device operational, schedules child interfaces up, and starts the net queue. Stop clears admin-up, stops the queue, downs/stops IB resources, and schedules child interfaces down. TX starts by consuming the pseudo header, validates ethertype, routes multicast through `ipoib_mcast_send()`, resolves unicast paths with `neigh_add_path()` or `unicast_arp_send()`, and sends through CM or UD once a neighbor has a valid connection/AH. Path lookup creates a `struct ipoib_path`, starts `ib_sa_path_rec_get()`, queues packets while unresolved, and replays queued neighbor/path packets in `path_rec_completion()`.

Neighbor cache operations use an RCU hash table with refcounted `ipoib_neigh` objects. A delayed reaper removes idle neighbors and send-only multicast groups. Device initialization allocates an ordered per-device workqueue, PD, lower RDMA resources, and neighbor hash. Parent initialization queries port MTU, P_Key, and GID; child initialization copies parent values and marks subinterface state. Module init creates the global workqueue, registers SA client/debugfs/netlink, and registers the IB client; removal unwinds children before parents.

## Dependencies
The file depends on Linux module/netdevice/rtnl/RCU/workqueue/skb/ARP/IPv4/IPv6 infrastructure and RDMA client/cache/GID/P_Key/SA APIs. It depends on all IPOIB companion files for transport init, multicast attach/restart, CM mode, VLAN children, ethtool, netlink link ops, and debugfs.

## Integration Points
This is the integration hub. `ipoib_netlink.c` calls `ipoib_intf_init()`, `__ipoib_vlan_add()`, `ipoib_set_mode()`, and `ipoib_set_umcast()`. `ipoib_vlan.c` uses child add/delete helpers. `ipoib_ib.c` calls path and multicast flushing and consumes netdev state. `ipoib_multicast.c` calls neighbor deletion for multicast GIDs. `ipoib_verbs.c` supplies lower RDMA transport operations. The IB core calls `ipoib_add_one()`, `ipoib_remove_one()`, and `ipoib_get_net_dev_by_params()` through `ib_client`.

## Risks
This file has broad concurrency exposure: rtnl, netdev locks, TX locks, `priv->lock`, RCU, workqueues, and SA callbacks all interact. Path and neighbor queues are bounded, causing drops under unresolved-destination pressure. Mode switching releases and reacquires rtnl around MTU/feature changes and path flushes. Parent/child unregister sequencing is delicate, especially because parent removal must prevent IB event callbacks and workqueue races before unregistering netdevices.

## Test and Build Signals
Build signals include module compilation with IPv6 enabled/disabled, CM enabled/disabled, and PF/VF capability paths. Runtime tests should cover module load/unload, parent interface creation per IB port, open/stop, unicast ARP/IP path resolution, multicast send, connected/datagram mode switching, TX timeout recovery, neighbor GC, child P_Key interfaces, netdev lookup by P_Key/GID/IP, and IB event-triggered flushes.
