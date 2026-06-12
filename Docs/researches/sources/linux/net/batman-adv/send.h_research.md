# Research: sources/linux/net/batman-adv/send.h

## Purpose

`send.h` declares the transmit and forwarding-queue API for batman-adv. It provides the shared interface between receive routing, client translation, gateway code, originator handling, and packet-forwarding cleanup.

## Important APIs/data structures

The header exposes helpers for forwarding packet allocation/free/steal/queue status, raw prepared skb transmission, broadcast and unicast skb transmission, originator-based sending, broadcast forwarding and scheduling, outstanding packet purge, unicast and unicast-4addr encapsulation, translation-table based sending, and gateway sending.

The most important data structures are `struct sk_buff`, `struct batadv_forw_packet`, `struct batadv_hard_iface`, `struct batadv_priv`, `struct batadv_orig_node`, `struct batadv_neigh_node`, `atomic_t` queue counters, and `spinlock_t` forwarding-list locks. It also imports batman-adv packet type constants from `uapi/linux/batadv_packet.h`.

## Control flow

Callers choose the appropriate level of abstraction. Low-level callers that already prepared a batman-adv header can use `batadv_send_skb_packet()`, `batadv_send_broadcast_skb()`, or `batadv_send_unicast_skb()`. Callers with an originator use `batadv_send_skb_to_orig()`. Callers with an Ethernet client destination use `batadv_send_skb_via_tt()` or `batadv_send_skb_via_tt_4addr()`, which are inline wrappers over `batadv_send_skb_via_tt_generic()` with the correct batman packet type.

Broadcast callers use `batadv_forw_bcast_packet()` when they retain ownership semantics around the original skb or `batadv_send_bcast_packet()` when the helper should consume it. Teardown and interface-removal paths use `batadv_purge_outstanding_packets()`.

## Dependencies

The header depends on `main.h`, Linux compiler/skbuff/spinlock/type headers, and batman-adv packet definitions. Implementations are in `send.c`, with route lookup provided by `routing.c` and destination lookup provided by `translation-table.c`.

## Integration points

This is a central integration header for routing, mesh interface transmit, fragmentation, gateway client, DAT, and OGMv1 forwarding. The inline TT wrappers standardize use of `BATADV_UNICAST` and `BATADV_UNICAST_4ADDR` so callers do not duplicate packet-type setup.

## Risks

The API has several consume-on-call conventions that callers must respect. The forwarding-packet APIs expose low-level queue manipulation, so misuse can leak queue credits or requeue stolen packets. The inline wrappers assume the skb contains an Ethernet payload suitable for TT lookup.

## Test/build signals

Compile signals include all callers resolving packet type constants and queue types. Behavioral validation should cover TT unicast and 4addr sends, gateway sends, broadcast forwarding, OGMv1 forwarding queue use, and cleanup on mesh or hard-interface teardown.
