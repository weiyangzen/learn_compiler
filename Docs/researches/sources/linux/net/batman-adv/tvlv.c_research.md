# Research: sources/linux/net/batman-adv/tvlv.c

## Purpose
`tvlv.c` implements the batman-adv TVLV API: registration of Type-Version-Length-Value containers for OGM advertisement, registration of handlers for incoming TVLV payloads, parsing of TVLV buffers from OGM/unicast/multicast packets, and construction of unicast TVLV packets.

## Important APIs/data structures
The public entry points are `batadv_tvlv_container_register()`, `batadv_tvlv_container_unregister()`, `batadv_tvlv_container_ogm_append()`, `batadv_tvlv_ogm_receive()`, `batadv_tvlv_handler_register()`, `batadv_tvlv_handler_unregister()`, `batadv_tvlv_containers_process()`, and `batadv_tvlv_unicast_send()`. The file manipulates `struct batadv_tvlv_container`, `struct batadv_tvlv_handler`, `struct batadv_priv_tvlv`, `struct batadv_tvlv_hdr`, and `struct batadv_unicast_tvlv_packet`.

## Control flow
Container registration allocates a variable-sized `batadv_tvlv_container`, fills its TVLV header and payload, removes any existing container with the same type/version under `container_list_lock`, and inserts the replacement. OGM append computes the total registered TVLV size, reallocates the OGM packet buffer to `packet_min_len + tvlv_len`, then serializes all registered containers after the OGM header. Receive-side processing walks the TVLV buffer header by header, rejects truncated entries by breaking out, looks up a matching handler under RCU, and dispatches according to packet type. OGM processing also calls interested handlers with `BATADV_TVLV_HANDLER_OGM_CIFNOTFND` when a configured type was absent. Unicast sending looks up the destination originator, allocates an skb, builds a `BATADV_UNICAST_TVLV` header and nested TVLV header, then hands it to `batadv_send_skb_to_orig()`.

## Dependencies
This file depends on kernel allocation, skb, hlist, RCU, spinlock, kref, byte-order, and Ethernet helpers. Within the listed subset it relies on declarations in `tvlv.h` and structures in `types.h`. It also integrates with `originator.h` and `send.h`, which are outside this work item.

## Integration points
The `bat_priv->tvlv.container_list` is the OGM advertisement source, while `bat_priv->tvlv.handler_list` is the receive dispatch table. Routing and forwarding code can call `batadv_tvlv_containers_process()` for TVLV-capable packet types and can use `batadv_tvlv_unicast_send()` for targeted control messages.

## Risks
The code is concurrency-sensitive: container lists use spinlocks, handler lists use RCU plus krefs, and unregister paths must balance references correctly. Length handling depends on network-byte-order `len` fields and must reject truncated data. `batadv_tvlv_handler_register()` calls `batadv_tvlv_handler_get()` while holding `handler_list_lock`, but the lookup itself takes only RCU read lock, so callers must preserve the intended lock/refcount ordering.

## Test/build signals
Compile coverage requires batman-adv packet and type definitions. Useful runtime signals include successful OGM TVLV append lengths, no `-E2BIG` for registered containers, correct handler callbacks for OGM/unicast/multicast packets, and no RCU/kref warnings during register/unregister cycles.
