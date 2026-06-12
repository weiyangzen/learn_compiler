# Research: sources/linux/net/batman-adv/routing.c

## Purpose

`routing.c` implements the batman-adv receive-side routing logic for ICMP, unicast, unicast TVLV, fragments, broadcast, and multicast packets. It also owns route updates for originators and packet-sequence restart protection. The file is the bridge between raw batman-adv packet reception and either local mesh-interface delivery or forwarding through the send layer.

## Important APIs/data structures

Public entry points include `batadv_update_route()`, `batadv_window_protected()`, `batadv_check_management_packet()`, `batadv_recv_icmp_packet()`, `batadv_recv_unicast_packet()`, `batadv_recv_unicast_tvlv()`, `batadv_recv_unhandled_unicast_packet()`, `batadv_recv_frag_packet()`, `batadv_recv_bcast_packet()`, optional `batadv_recv_mcast_packet()`, and `batadv_find_router()`.

The central data structures are `struct sk_buff`, `struct batadv_priv`, `struct batadv_orig_node`, `struct batadv_orig_ifinfo`, `struct batadv_neigh_node`, and packet headers from `uapi/linux/batadv_packet.h`: ICMP, unicast, unicast-4addr, unicast TVLV, fragment, broadcast, and multicast. Route state is stored in originator ifinfo router pointers under `orig_node->neigh_list_lock`; broadcast duplicate state uses `orig_node->bcast_bits`, `last_bcast_seqno`, and `bcast_seqno_lock`.

## Control flow

Route updates go through `batadv_update_route()`, which compares the current router with the proposed neighbor and calls `_batadv_update_route()` only on changes. `_batadv_update_route()` swaps the RCU router pointer, updates references, logs route add/change/delete events, and clears global TT entries when a route is deleted.

`batadv_find_router()` returns the next hop for an originator. In normal mode it uses `batadv_orig_router_get()`. When bonding is enabled for first-hop traffic, it rotates among acceptable interface candidates using `last_bonding_candidate` and the algorithm-specific neighbor comparison hooks.

ICMP receive starts with header and Ethernet address validation, appends record-route data for echo packets when present, handles packets addressed to the local node, generates TTL-exceeded replies, or forwards to the target originator with decremented TTL. Throughput-meter ICMP packets are handed to `batadv_tp_meter_recv()`.

Unicast receive validates the outer Ethernet destination, verifies and possibly repairs TTVN-based routing with `batadv_check_unicast_ttvn()`, delivers local packets through DAT snooping and `batadv_interface_rx()`, or forwards them through `batadv_route_unicast_packet()`. Fragment receive may forward, buffer, merge, and then reinject merged packets into `batadv_batman_skb_recv()`. Broadcast receive checks duplicates and restart windows before rebroadcasting with `batadv_forw_bcast_packet()` and delivering locally. Multicast receive, when compiled in, processes multicast TVLVs before optional local decapsulation.

## Dependencies

This file depends on Linux networking primitives (`sk_buff`, Ethernet helpers, RCU, krefs, spinlocks, jiffies) and batman-adv modules for bit arrays, bridge loop avoidance, DAT, fragmentation, hard interfaces, logging, mesh delivery, originators, send routines, throughput meter, translation table, and TVLV processing.

## Integration points

It is called by the main packet demultiplexer for each batman-adv packet type. It sends packets through `send.c`, resolves clients through `translation-table.c`, updates TT state on route deletion, delegates throughput tests to `tp_meter.c`, and uses BLA/DAT hooks before deciding whether traffic is forwarded or delivered to the mesh interface. Algorithm-specific neighbor selection comes from `bat_priv->algo_ops`.

## Risks

The main risks are skb ownership mistakes, stale pointer use around RCU/refcount boundaries, and inconsistent checksum updates when TTVN rerouting mutates packet headers. Broadcast duplicate protection relies on correct sequence arithmetic and restart windows. Bonding route rotation is sensitive to refcount and lock ordering. Receive handlers must also preserve the distinction between `NET_RX_*`, `NET_XMIT_*`, and consumed skb semantics.

## Test/build signals

Build coverage should include configurations with and without `CONFIG_BATMAN_ADV_MCAST` and `CONFIG_BATMAN_ADV_BATMAN_V`. Runtime signals include successful ICMP echo/reply and traceroute behavior, unicast delivery after client roaming, fragment reassembly, broadcast duplicate suppression, DAT/BLA interaction, and counters such as forward, fragment, and multicast receive counters.
