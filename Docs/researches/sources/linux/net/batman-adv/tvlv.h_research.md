# Research: sources/linux/net/batman-adv/tvlv.h

## Purpose
`tvlv.h` is the public batman-adv header for TVLV container and handler operations. It exposes the functions implemented in `tvlv.c` to the rest of the batman-adv subsystem.

## Important APIs/data structures
The header declares container APIs for registering, unregistering, and appending TVLVs to OGM buffers. It declares receive APIs for OGM TVLV handling and generic TVLV buffer processing. It also declares handler registration with three callback shapes: OGM callbacks, unicast TVLV callbacks, and multicast skb callbacks. The functions depend on `struct batadv_priv`, `struct batadv_orig_node`, `struct batadv_ogm_packet`, and `struct sk_buff`.

## Control flow
The header itself has no executable flow, but it defines the call contract used by producers and consumers. Producers register TVLV payloads with a type/version pair and later call the OGM append helper. Consumers register callbacks for type/version pairs and receive dispatch from OGM, unicast, or multicast parsing paths. `batadv_tvlv_unicast_send()` is the outbound path for sending one typed TVLV payload to a known destination.

## Dependencies
It includes `main.h`, `linux/skbuff.h`, `linux/types.h`, and `uapi/linux/batadv_packet.h`. The inclusion of `main.h` supplies batman-adv private type declarations; the UAPI packet header supplies packet and TVLV wire types.

## Integration points
The header is the coupling point between TVLV internals and batman-adv features such as translation table, multicast, gateway, and distributed ARP logic. In this subset, its implementation and relevant state types are in `tvlv.c` and `types.h`.

## Risks
Callback signatures are part of an internal ABI. Changing argument order, ownership expectations, or return-value semantics would break callers. The `void *` TVLV payloads require every consumer to validate length and version before interpreting data.

## Test/build signals
Build success confirms that all users see consistent prototypes. Runtime validation comes from features registering a handler, receiving a matching type/version payload, and unregistering without stale references.
