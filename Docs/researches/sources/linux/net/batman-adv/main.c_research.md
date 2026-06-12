# Research: sources/linux/net/batman-adv/main.c

## Purpose
`main.c` is the module-level entry point and a central runtime utility file for B.A.T.M.A.N. advanced. It initializes and tears down global resources, initializes per-mesh-interface subsystem state, dispatches incoming batman-adv packets to packet-type handlers, exposes common helpers for MAC ownership, encapsulation size, VLAN extraction, packet priority, and kernel uevents.

## Important APIs and Data Structures
- Global `batadv_hardif_list` and `batadv_hardif_generation` track hard-interface registration state; comments require `rtnl_lock()` for list mutations and RCU for traversal.
- Static `batadv_rx_handler[256]` maps batman-adv packet type bytes to receive callbacks.
- Global `batadv_event_workqueue` backs delayed subsystem work such as originator and multicast maintenance.
- `batadv_mesh_init()` initializes locks, lists, originator, TT, B.A.T.M.A.N. V, BLA, DAT, gateway, and multicast state.
- `batadv_mesh_free()` shuts a mesh interface down in dependency-aware order.
- `batadv_batman_skb_recv()` is the registered ETH_P_BATMAN packet receive path for active hard interfaces.
- Utility exports include `batadv_is_my_mac()`, `batadv_max_header_len()`, `batadv_skb_set_priority()`, `batadv_get_vid()`, `batadv_vlan_ap_isola_get()`, and receive-handler register/unregister helpers.

## Control Flow
- Module initialization runs TT cache setup, hardif list init, algorithm setup, receive handler table setup, batman IV/V and tp-meter init, event workqueue creation, netdevice notifier registration, rtnl link registration, and generic netlink registration. On workqueue allocation failure, it destroys the TT cache and returns `-ENOMEM`.
- Module exit unregisters netlink, rtnl link ops, and netdevice notifier, destroys the event workqueue, waits for RCU callbacks, and destroys the TT cache.
- Mesh initialization prepares all spinlocks and list heads, then initializes originator, TT, B.A.T.M.A.N. V, BLA, DAT, gateway, and multicast pieces. Any failure moves the mesh state through deactivating, unwinds prior subsystems in reverse order, purges outstanding packets, and returns to inactive.
- Mesh free marks the mesh deactivating, purges queued packets, stops tp-meter sessions, frees gateway nodes, algorithm/DAT/BLA/multicast/TT/originator/gateway state, releases per-CPU counters, and marks inactive.
- Incoming skb receive validates the hard-interface refcount, skb writability, minimum header bytes, Ethernet header, mesh attachment, active mesh state, active hardif status, and compatibility version before indexing `batadv_rx_handler` by packet type.
- `batadv_recv_handler_init()` installs drop handlers by default, unhandled-unicast handlers for the unicast range, compile-time packet layout checks, and concrete handlers for broadcast, multicast, unicast, TVLV unicast, ICMP, and fragments.

## Dependencies
- Directly coordinates with algorithm modules, B.A.T.M.A.N. IV/V, hard interfaces, routing, send, translation table, DAT, BLA, gateway, multicast, netlink, originator, and tp-meter code.
- Uses kernel networking primitives such as `struct sk_buff`, `struct net_device`, packet type receive callbacks, RCU, krefs, spinlocks, workqueues, rtnetlink, generic netlink, VLAN/IP helpers, and module init/exit.
- Depends on UAPI packet definitions from `uapi/linux/batadv_packet.h` and `uapi/linux/batman_adv.h`.

## Integration Points
- `batadv_link_ops` from `mesh-interface.c` is registered here during module load.
- `batadv_netlink_register()` and `batadv_netlink_unregister()` expose module control and dumps to userspace.
- Hard-interface notifier registration ties lower network devices into the mesh lifecycle.
- Packet dispatch integrates with handlers implemented in routing, multicast, fragmentation, TVLV, and ICMP paths.
- `batadv_throw_uevent()` builds gateway/BLA uevents for userspace listeners.
- `batadv_get_vid()` and `batadv_vlan_ap_isola_get()` are shared by transmit, receive, and filtering paths.

## Risks
- Receive dispatch indexes by untrusted packet type after only minimal packet-version parsing, so handler-table initialization and registration correctness are critical.
- The file relies heavily on ordered teardown; freeing TT and originator structures in the wrong order can leave deferred RCU callbacks observing freed dependent state.
- `batadv_get_vid()` reads the Ethernet header at `skb->data + header_len`; callers must ensure enough linear data exists for at least an Ethernet header before calling.
- `batadv_skb_set_priority()` safely uses `skb_header_pointer()`, but priority behavior depends on correct offsets after encapsulation/decapsulation.
- Workqueue and RCU sequencing are central; delayed work not canceled by subsystem free paths can race with mesh deactivation.

## Test and Build Signals
- Compile-time `BUILD_BUG_ON()` checks validate packet structure sizes and skb control-buffer capacity.
- Module init return paths give early build/runtime signals for TT cache and workqueue allocation failures.
- Runtime validation signals include version mismatch debug logs and dropped-packet counters through caller paths.
- Meaningful tests would exercise module load/unload, mesh interface create/destroy, packet receive for supported and unsupported packet types, VLAN VID parsing, skb priority derivation for VLAN/IPv4/IPv6, and subsystem init failure unwinding.
