# Research: sources/linux/net/batman-adv/gateway_client.h

## Purpose
Declares gateway client APIs used by TVLV handling, routing, DHCP processing, netlink dumping, and mesh teardown.

## Important APIs/data structures
The header exports gateway election and reselection functions, selected gateway/originator accessors, gateway node update/delete/free/get/release helpers, netlink dump function, DHCP recipient parser, out-of-range detector, and inline `batadv_gw_node_put()`. It uses `struct batadv_gw_node`, `struct batadv_orig_node`, `struct batadv_tvlv_gateway_data`, `struct sk_buff`, and `enum batadv_dhcp_recipient`.

## Control flow
The declared functions are typically called in this order: gateway TVLV creates or updates nodes, election checks set the reselection flag, periodic or triggered election selects a current gateway, DHCP paths query current state, and teardown frees nodes. The inline put helper centralizes kref release through `batadv_gw_node_release()`.

## Dependencies
Depends on core batman-adv definitions, Linux kref/netlink/skb types, and packet enum definitions from `uapi/linux/batadv_packet.h`.

## Integration points
Used by `gateway_common.c`, mesh TX logic handling DHCP, netlink command implementations, originator cleanup, and hard-interface removal paths.

## Risks
The selected gateway accessors return referenced objects; callers must release them. The DHCP parser can adjust header offsets and pull skb data, so callers should pass mutable skb state intentionally. Header signature consistency with implementation is important because these functions are cross-module hooks.

## Test/build signals
Build verifies all gateway client consumers agree on signatures and visible enum types. Tests should include refcount-safe selected gateway access, DHCP recipient classification, and gateway dump behavior when no primary interface is active.
