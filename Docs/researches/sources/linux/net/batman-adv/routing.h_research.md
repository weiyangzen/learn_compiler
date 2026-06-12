# Research: sources/linux/net/batman-adv/routing.h

## Purpose

`routing.h` declares the receive-routing interface used by the batman-adv packet dispatcher and by other subsystems that need route lookup, route updates, or sequence-window protection. It is a compact public contract for `routing.c`.

## Important APIs/data structures

The header exposes packet receive handlers for ICMP, unicast, fragments, broadcast, multicast, unicast TVLV, and unhandled unicast packet types. It also exposes `batadv_check_management_packet()` for management-frame prevalidation, `batadv_update_route()` for originator next-hop updates, `batadv_find_router()` for next-hop selection, and `batadv_window_protected()` for sequence restart protection.

The API primarily uses `struct sk_buff`, `struct batadv_priv`, `struct batadv_hard_iface`, `struct batadv_orig_node`, and `struct batadv_neigh_node`. The header includes `main.h`, `linux/skbuff.h`, and `linux/types.h`, so callers receive the core batman-adv and kernel type definitions needed for these declarations.

## Control flow

Consumers generally call one receive handler after packet type demultiplexing. Each handler consumes or frees the skb according to the implementation contract in `routing.c`. Route maintenance code calls `batadv_update_route()` when the best neighbor changes. Send-side code calls `batadv_find_router()` when it needs a next hop to an originator.

The multicast receive declaration is conditional. With `CONFIG_BATMAN_ADV_MCAST`, the real implementation is declared. Without it, the inline fallback frees the skb and returns `NET_RX_DROP`, preserving the same call shape while making multicast support optional at build time.

## Dependencies

The header depends on the packet-routing implementation in `routing.c`, the core batman-adv definitions from `main.h`, and Linux skb/type definitions. The multicast fallback depends on `kfree_skb()` and `NET_RX_DROP` being available through the included headers.

## Integration points

The declarations connect the packet dispatcher, send path, originator logic, and optional multicast subsystem. `batadv_find_router()` is also an integration point for `send.c` because transmit code resolves next hops through routing rather than duplicating route selection logic.

## Risks

Because handlers consume skb ownership, callers must not reuse skb pointers after calling these APIs unless the implementation explicitly leaves ownership unchanged. The multicast inline fallback must stay semantically aligned with the real handler enough for callers to be configuration-independent. Any signature change here has broad impact across packet receive and transmit paths.

## Test/build signals

Compile signals include successful builds with multicast enabled and disabled. API-level validation should confirm all receive handlers are registered by the packet dispatcher and that `batadv_find_router()` callers release returned neighbor references according to the implementation contract.
