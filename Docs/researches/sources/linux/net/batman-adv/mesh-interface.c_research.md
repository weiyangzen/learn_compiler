# Research: sources/linux/net/batman-adv/mesh-interface.c

## Purpose
`mesh-interface.c` implements the virtual batman-adv mesh network device. It owns netdev operations, transmit and receive handoff to the Linux stack, VLAN private objects, per-interface defaults, ethtool stats, rtnl link creation/destruction, and slave hard-interface add/remove operations.

## Important APIs and Data Structures
- `batadv_skb_head_push()` ensures writable skb headroom before pushing encapsulation headers.
- `batadv_interface_tx()` is the mesh netdev transmit path.
- `batadv_interface_rx()` decapsulates accepted batman-adv payloads into Ethernet frames delivered through `netif_rx()`.
- VLAN helpers include `batadv_meshif_create_vlan()`, `batadv_meshif_vlan_get()`, `batadv_meshif_vlan_release()`, and the internal destroy path.
- `batadv_netdev_ops` wires netdev callbacks for init, stats, VLAN add/kill, MAC address, MTU, rx mode, transmit, address validation, and slave management.
- `batadv_ethtool_ops` exposes driver info and per-counter statistics.
- `batadv_link_ops` exposes rtnl link kind `"batadv"` with private size, setup, policy, validation, newlink, and dellink handlers.

## Control Flow
- Transmit first requires an active mesh, clears skb control block, derives VLAN ID, rejects batman-in-batman packets, lets BLA inspect the frame, learns the source client in the TT, snoops DAT data, drops STP/ECTP control destinations, and then chooses broadcast, gateway, TT unicast, multicast-as-unicasts, or native batman-adv multicast forwarding.
- Broadcast transmit obtains the selected primary hard interface, optionally delays ARP requests for DAT, pushes a `batadv_bcast_packet`, fills version/TTL/type/originator/sequence number, and schedules the broadcast send.
- Unicast transmit handles DHCP-to-gateway, multicast optimized forwarding, native multicast forwarding, DAT ARP handling, and TT-based destination lookup. It updates TX counters on success and TX-dropped counters on local drops or failed consumed sends.
- Receive pulls the parsed batman-adv header, resets netfilter state, validates Ethernet/VLAN payloads, rejects encapsulated batman-adv ethertype, updates RX counters, lets BLA consume if needed, adds temporary TT entries for source learning, enforces AP isolation, and injects the skb to the local network stack.
- Mesh-interface late init sets lockdep classes, allocates per-CPU counters, initializes default atomic config values, randomizes fragment sequence numbers, selects the routing algorithm if needed, and calls `batadv_mesh_init()`.
- Newlink optionally selects a routing algorithm from netlink attributes before `register_netdevice()`. Dellink disables all lower hard interfaces, destroys the untagged VLAN object, and queues unregister.

## Dependencies
- Uses core helpers from `main.c`/`main.h`, algorithm selection, hard-interface enable/disable, BLA, DAT, gateway, multicast, send, and translation-table APIs.
- Depends on kernel netdev, rtnetlink, ethtool, per-CPU allocation, RCU, kref, VLAN, skb, and bridge-adjacent device APIs.
- Conditional feature defaults are controlled by config options for BLA, DAT, multicast, debug, and B.A.T.M.A.N. V.

## Integration Points
- `batadv_link_ops` is registered and unregistered by `main.c`.
- Netlink link creation uses `IFLA_BATADV_ALGO_NAME` to preselect a routing algorithm.
- Hard interfaces are attached through `ndo_add_slave` and detached through `ndo_del_slave`.
- TT integration is used for local client learning, mesh-interface MAC/VLAN entries, and temporary global source entries.
- Multicast integration starts in the transmit path through `batadv_mcast_forw_mode()`, `batadv_mcast_forw_send()`, and `batadv_mcast_forw_mcsend()`.

## Risks
- `batadv_interface_tx()` is dense and mutates/rechecks skb headers after helper calls that can reallocate data; missing a header refresh would be a high-risk bug.
- VLAN object creation and destruction rely on krefs plus RCU list deletion; incorrect reference pairing can leak VLAN objects or free them too early.
- Transmit path drops frames after TT learning decisions; callers see `NETDEV_TX_OK` even for many internal drops, so counters/logging are important for diagnosis.
- AP isolation depends on VLAN-specific state and TT isolation information; mismatched VID extraction can cause wrong filtering.
- Netdev private destruction calls `batadv_mesh_free()` and then `rcu_barrier()`, so subsystem free paths must have canceled their delayed work before private memory is released.

## Test and Build Signals
- Build signals include successful compilation of netdev ops, rtnl link ops, ethtool stats table against `BATADV_CNT_NUM`, and feature-conditional counters.
- Runtime tests should cover `ip link add type batadv`, selecting valid/invalid routing algorithms, enslaving/removing hard interfaces, MTU changes versus lower-device limits, VLAN add/kill including VID zero, MAC address changes updating TT entries, multicast transmit mode selection, AP isolation drops, and mesh-interface destruction with active lower interfaces.
