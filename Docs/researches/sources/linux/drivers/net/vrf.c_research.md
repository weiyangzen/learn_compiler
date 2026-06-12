# Research: sources/linux/drivers/net/vrf.c

## Purpose
`vrf.c` implements the Linux VRF master netdevice. It creates L3 master devices tied to routing tables, enslaves lower devices, redirects local output through VRF routing domains, adjusts receive paths for enslaved devices, manages automatic l3mdev FIB rules, and exposes per-netns strict table-sharing policy.

## Important APIs/Data Structures
- `struct net_vrf` is the per-device private state: IPv4/IPv6 dst objects, IPv6 FIB table pointer, table id, map-list node, and ifindex.
- `struct netns_vrf` is per-network-namespace state holding the one-time FIB-rule flag, VRF table map, and optional sysctl header.
- `struct vrf_map` and `struct vrf_map_elem` maintain table-id to VRF mappings, shared-table accounting, and strict-mode enforcement.
- `vrf_link_ops` registers the rtnetlink kind `vrf`, validates `IFLA_VRF_TABLE`, creates/deletes links, and fills link/slave netlink attributes.
- `vrf_netdev_ops` provides initialization, uninitialization, transmit, MAC address change, and slave add/delete callbacks.
- `vrf_l3mdev_ops` integrates with the l3mdev core for FIB table lookup, L3 receive, L3 output, and IPv6 link-scope lookup.
- `vrf_fib_rule()` and `vrf_add_fib_rules()` synthesize l3mdev FIB rules for IPv4, IPv6, and optional multicast routing families.

## Control Flow
Module initialization registers a netdevice notifier, per-netns storage, l3mdev table lookup callback, and rtnetlink link ops. Per-netns init prepares the VRF map, defaults to adding FIB rules on the first VRF, and registers the `net/vrf/strict_mode` sysctl when enabled.

Creating a VRF link requires `IFLA_VRF_TABLE`; the code stores the table id, marks the device as an L3 master, registers the netdevice, records the assigned ifindex in the table map, and adds default l3mdev FIB rules once per namespace. Device init creates IPv4 and IPv6 dst entries that point back to the VRF device so local output can be routed through the VRF xmit path.

Enslaving a lower device marks it as `IFF_L3MDEV_SLAVE`, links it to the VRF master, and cycles the interface to flush neighbor and route state. Removing a slave unlinks the upper device, clears the slave flag, optionally waits for RCU readers, and cycles the lower device again. NETDEV_UNREGISTER notifications remove slave references for unregistering lower devices.

Transmit from the VRF device accepts IPv4 or IPv6 packets, performs a route lookup in the VRF table using the VRF ifindex, handles local-destination loopback by reinjecting to RX, strips the synthetic Ethernet header, and sends through local-output and post-routing netfilter hooks. Receive through l3mdev switches `skb->dev` and `skb_iif` to the VRF for most IPv4/IPv6 traffic, preserves special IPv6 neighbor-discovery handling, mirrors packets to packet taps with a synthetic Ethernet header when needed, and invokes pre-routing hooks.

## Dependencies
- Linux netdevice, rtnetlink, l3mdev, FIB rules, IPv4/IPv6 route/FIB, netfilter, conntrack, neighbor, per-netns generic storage, sysctl, hashtable, and per-CPU dstats APIs.
- Optional IPv6, IPv4 multicast multiple tables, IPv6 multicast multiple tables, and sysctl build-time features.
- The device is modeled on Ethernet helpers but functions as an L3 master rather than a physical Ethernet device.

## Integration Points
- User space creates devices through rtnetlink `kind "vrf"` with `IFLA_VRF_TABLE`.
- Lower interfaces attach via normal master/slave netdev APIs and are visible through `IFLA_VRF_PORT_TABLE`.
- The l3mdev core calls `vrf_l3_rcv`, `vrf_l3_out`, and table lookup hooks to steer traffic and lookups into the VRF table.
- Netfilter hooks are intentionally invoked for local out, pre-routing, and post-routing paths with adjusted device context.
- Sysctl `net/vrf/strict_mode` controls whether multiple VRF devices may share a routing table.

## Risks
- VRF table mapping and strict mode depend on RTNL plus the internal spinlock; changing registration/unregistration order can leave stale table-to-ifindex state.
- Packet path code rewrites `skb->dev`, `skb_iif`, dst entries, packet type, conntrack state, and synthetic MAC headers; subtle changes can break tcpdump visibility, netfilter behavior, or local delivery.
- IPv6 neighbor discovery and strict/link-scope routing are special-cased; broad changes to IPv6 receive handling can regress link-local traffic.
- Default noqueue behavior has a direct-output fast path, while configured qdiscs use redirect through VRF dst entries; both paths must remain equivalent for routing and hooks.
- First-VRF FIB rule installation is per namespace and rolls back on partial failure; multicast-family build options add more rollback edges.
- Device cycling during slave add/remove can fail, leaving route/neighbor tables potentially stale.

## Test/Build Signals
- Build coverage depends on `CONFIG_NET_VRF`, with additional paths under IPv6, multicast multiple-table, conntrack, and sysctl options.
- Basic runtime tests should create a VRF with a table id, enslave and remove lower interfaces, verify automatic l3mdev rules, and route IPv4/IPv6 traffic through the VRF table.
- Strict-mode tests should reject shared tables when enabled and reject enabling strict mode while tables are already shared.
- Packet-path tests should cover local output, forwarded output through slave devices, local-destination loopback, multicast/broadcast exceptions, IPv6 neighbor discovery, netfilter hook visibility, and packet capture on the VRF device.
