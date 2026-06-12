# Research: sources/linux/drivers/net/vxlan/vxlan_core.c

## Purpose

`vxlan_core.c` is the main Linux VXLAN tunnel driver implementation. It registers the `vxlan` rtnetlink link kind, creates and destroys VXLAN net devices, owns per-network-namespace socket lists, manages forwarding database entries, handles UDP tunnel receive callbacks, and performs VXLAN encapsulation on transmit. It also connects VXLAN devices to bridge FDB/MDB operations, switchdev offload notifications, nexthop events, multicast membership helpers, VNI filtering, and rtnetlink attribute encode/decode.

## Important APIs/Data Structures

The file exports `vxlan_dev_create()`, `vxlan_fdb_find_uc()`, `vxlan_fdb_replay()`, and `vxlan_fdb_clear_offload()` for other kernel code. Internal netdevice operations are collected in `vxlan_netdev_ether_ops` and `vxlan_netdev_raw_ops`; the Ethernet variant exposes FDB and MDB netdev operations, while the raw/GPE variant keeps only tunnel metadata and transmit/lifecycle operations.

Important state includes `struct vxlan_net`, accessed through `vxlan_net_id`, with `vxlan_list`, per-port `sock_list`, and a nexthop notifier. Per-device state is the private `struct vxlan_dev` allocated through `vxlan_link_ops.priv_size`; the file uses its `cfg`, `default_dst`, `fdb_hash_tbl`, `fdb_list`, sockets, timer, GRO cells, MDB table, and optional VNI group. FDB state is represented by `struct vxlan_fdb` from `vxlan_private.h`, keyed by MAC and source VNI, with either a list of `struct vxlan_rdst` remotes or a referenced nexthop group. `vxlan_fdb_flush_desc` and `vxlan_fdb_rht_params` describe FDB flush filtering and rhashtable layout.

The rtnetlink API is centered on `vxlan_policy`, `vxlan_validate()`, `vxlan_nl2conf()`, `vxlan_config_validate()`, `vxlan_newlink()`, `vxlan_changelink()`, `vxlan_dellink()`, `vxlan_get_size()`, and `vxlan_fill_info()`. Module entry and exit are `vxlan_init_module()` and `vxlan_cleanup_module()`.

## Control Flow

Module initialization registers per-net state, netdevice and switchdev notifiers, rtnetlink link ops, and VNI-filter rtnetlink handlers. Per-net init initializes socket hash heads and registers a nexthop notifier. New links are decoded from `IFLA_VXLAN_*` attributes into `struct vxlan_config`; validation fills defaults, rejects incompatible address families, multicast-without-link cases, invalid GPE combinations, duplicate VNIs, and unsupported IPv6 scenarios. Device creation applies configuration, registers the netdevice, links a lower device when required, configures the link, creates a default all-zero FDB entry when a default remote exists, and links the device into the namespace VXLAN list.

Open calls `vxlan_sock_add()` to reuse or create IPv4/IPv6 UDP tunnel sockets, attaches the device or VNI nodes to socket VNI hash buckets, joins multicast groups, and starts the FDB ageing timer. Stop leaves multicast groups, deletes the timer, flushes non-permanent learned FDB state, and releases sockets. Uninit tears down MDB state, optional VNI group state, GRO cells, and the FDB rhashtable.

Receive enters through the UDP tunnel socket callback `vxlan_rcv()`. It validates VXLAN flags and reserved bits, locates the target device by socket and VNI, pulls the VXLAN header, handles remote checksum receive, creates metadata dst state in collect-metadata mode, parses GBP/GPE options, learns source MACs via `vxlan_snoop()` when learning is enabled, performs ECN decapsulation, updates device and per-VNI stats, and injects the packet through GRO cells. Drop paths map errors to `skb_drop_reason` and update error/drop counters where appropriate.

Transmit starts at `vxlan_xmit()`. Collect-metadata packets either carry tunnel metadata directly or bridge-mode VNI/nexthop data. Proxy ARP/ND and route short-circuit logic can consume or rewrite packets before normal forwarding. If MDB is active, multicast packets may be routed through `vxlan_mdb_entry_skb_get()` and `vxlan_mdb_xmit()`. Otherwise the destination MAC and VNI are looked up in the FDB, with fallback to the all-zero entry and optional L2 miss notification. `vxlan_xmit_one()` resolves IPv4/IPv6 routes, applies local-bypass optimization, handles PMTU, builds VXLAN/GBP/GPE headers, and sends through UDP tunnel transmit helpers. Nexthop-backed FDB entries select a remote path before calling the same encapsulation path.

## Dependencies

This file depends on core kernel networking headers for UDP tunnels, rtnetlink, GRO, ARP/ND, ECN, net namespaces, nexthop, switchdev, and IPv6 conditional support. It includes `vxlan_private.h` for shared FDB state, address helpers, and prototypes implemented by the sibling VXLAN files. It calls helper APIs implemented in the listed VXLAN helper files: multicast membership in `vxlan_multicast.c`, VNI filter lifecycle and accounting in `vxlan_vnifilter.c`, and MDB management/transmit in `vxlan_mdb.c`.

## Integration Points

Rtnetlink integration exposes `ip link add type vxlan`, link changes, deletion, and link dumps through `vxlan_link_ops`. Netdevice integration exposes open/stop/xmit/MTU/FDB/MDB callbacks. UDP tunnel integration happens through shared or private sockets configured with `setup_udp_tunnel_sock()` and through UDP tunnel offload notifications. Bridge and switchdev integration is visible in FDB notifications, bridge MDB callbacks, switchdev FDB offload events, and external learning add/delete handling. Nexthop integration lets FDB entries reference multipath FDB nexthop groups and flushes VXLAN FDB entries when a referenced nexthop is deleted. Per-net cleanup removes all VXLAN devices and asserts socket-list cleanup.

## Risks

The file has many lock-domain crossings: RTNL protects socket/device list updates, `hash_lock` protects FDB mutation, RCU protects lookup and packet paths, and per-net exit runs with rtnl cleanup semantics. Bugs in those boundaries can produce use-after-free, duplicate VNI registration, or stale socket references. Attribute validation is security-sensitive because reserved VXLAN bits, metadata mode, GPE, UDP checksums, and IPv6 scope rules affect packet parsing. FDB update/replace/append logic has subtle rollback paths around notifications, nexthop conversion, and multicast/all-zero entries. Local bypass and route-short-circuit paths bypass encapsulation and must keep stats, learning, and skb ownership correct. Changelink and multicast updates are risky because remote group changes interact with VNI-filter default FDB entries and IGMP membership.

## Test/Build Signals

Build coverage requires `CONFIG_VXLAN` with IPv4 and optionally IPv6; IPv6 code is guarded with `IS_ENABLED(CONFIG_IPV6)`. Runtime signals include successful registration of the `vxlan` rtnetlink kind, `ip link` create/change/delete operations, FDB add/delete/dump/get and bulk flush netdev ops, bridge MDB add/delete/dump/get paths, multicast group joins on device open, and UDP tunnel receive/offload notifications. Useful behavioral tests include VXLAN packet RX/TX over IPv4 and IPv6, collect-metadata mode, GPE and GBP modes, VNI filter mode, multicast remotes, MDB multicast replication, FDB learning/ageing, nexthop-backed FDB forwarding, switchdev offload notifications, lower-device unregister cleanup, and net namespace teardown.
