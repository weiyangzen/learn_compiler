# Research: sources/linux/net/batman-adv/send.c

## Purpose

`send.c` implements batman-adv transmit helpers: sending prepared packets through hard interfaces, encapsulating payloads as unicast or unicast-4addr packets, resolving destinations through the translation table or gateway subsystem, and managing delayed forwarding queues for broadcasts and OGMv1 packets.

## Important APIs/data structures

Public APIs include `batadv_send_skb_packet()`, `batadv_send_broadcast_skb()`, `batadv_send_unicast_skb()`, `batadv_send_skb_to_orig()`, `batadv_send_skb_prepare_unicast_4addr()`, `batadv_send_skb_unicast()`, `batadv_send_skb_via_tt_generic()`, `batadv_send_skb_via_gw()`, `batadv_forw_packet_alloc()`, `batadv_forw_packet_free()`, `batadv_forw_packet_steal()`, `batadv_forw_packet_ogmv1_queue()`, `batadv_forw_bcast_packet()`, `batadv_send_bcast_packet()`, `batadv_forw_packet_is_rebroadcast()`, and `batadv_purge_outstanding_packets()`.

Important structures are `struct sk_buff`, `struct batadv_hard_iface`, `struct batadv_neigh_node`, `struct batadv_orig_node`, `struct batadv_forw_packet`, delayed work items, hlist forwarding queues, and batman-adv unicast and unicast-4addr packet headers.

## Control flow

Low-level transmission begins in `batadv_send_skb_packet()`: it validates the outgoing hard interface, pushes an Ethernet header, fills source/destination/protocol fields, assigns the skb device, and calls `dev_queue_xmit()`. Broadcast and unicast helpers select the destination MAC and delegate to this function.

Originator transmission uses `batadv_send_skb_to_orig()`, which calls `batadv_find_router()`, fragments oversized packets when fragmentation is enabled, and otherwise sends to the selected neighbor. Higher-level unicast helpers push batman-adv headers first. `batadv_send_skb_via_tt_generic()` resolves a client destination with `batadv_transtable_search()`, while `batadv_send_skb_via_gw()` uses the selected gateway originator.

Broadcast forwarding clones skb data per outgoing interface. Immediate sends happen when no delay is requested, and extra retransmissions are represented by `struct batadv_forw_packet` objects queued on delayed work. Queue operations use list locks and a cleanup list marker so purge paths and running work items can coordinate ownership. `batadv_send_outstanding_bcast_packet()` sends queued clones, decrements remaining retransmissions, requeues if needed, or steals and frees the forwarding packet.

## Dependencies

This file depends on Linux skb, workqueue, hlist, RCU, kref, atomic, and netdevice APIs. Internal dependencies include DAT, fragmentation, gateway client, hard-interface logic, logging, mesh-interface state, originator lookup, routing for next-hop selection, and translation-table lookup.

## Integration points

`routing.c` forwards received traffic through these helpers. Upper mesh transmit code can send through TT or gateway wrappers. Fragmentation is integrated at `batadv_send_skb_to_orig()`. DAT can suppress queued broadcast retransmissions, and hard-interface neighbor logic can suppress unnecessary rebroadcasts. Interface teardown calls `batadv_purge_outstanding_packets()` to cancel delayed broadcast and OGMv1 work.

## Risks

The highest risks are skb ownership and clone mutability. Many functions consume the skb regardless of success, and broadcast queuing clones skbs that callers must no longer assume are uniquely writable. Forwarding queues are concurrency-sensitive: delayed work, purge, and queue steal operations all coordinate via hlist state and locks. Fragmentation and unicast encapsulation must preserve packet priority, TTVN, and header layout. Return-code translation between `dev_queue_xmit()`, `NET_XMIT_*`, and `NETDEV_TX_*` requires care.

## Test/build signals

Build coverage should include fragmentation and B.A.T.M.A.N. V configurations. Runtime signals include successful unicast delivery through TT lookup, gateway forwarding, broadcast rebroadcast counts per interface, purge behavior during interface shutdown, DAT-suppressed broadcasts, and stable queue counters under broadcast load.
