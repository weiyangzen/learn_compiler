# Research: sources/linux/net/batman-adv/gateway_client.c

## Purpose
Manages client-side gateway selection and gateway-node state. It tracks originators advertising gateway bandwidth, elects the best gateway through algorithm hooks, emits gateway uevents, dumps gateway state, parses DHCP traffic direction, and detects DHCP requests sent to stale gateways.

## Important APIs/data structures
Exports selected-gateway accessors, `batadv_gw_reselect()`, `batadv_gw_check_client_stop()`, `batadv_gw_election()`, `batadv_gw_check_election()`, gateway node update/delete/free/get/release helpers, `batadv_gw_dump()`, `batadv_gw_dhcp_recipient_get()`, and `batadv_gw_out_of_range()`. Core state lives in `bat_priv->gw.curr_gw`, `gateway_list`, `list_lock`, `generation`, `reselect`, mode, and `struct batadv_gw_node`.

## Control flow
Gateway TVLV handling elsewhere calls `batadv_gw_node_update()` to add, update, or remove gateway nodes. Election runs only in client mode and uses `algo_ops->gw.get_best_gw_node()` plus `is_eligible()` checks to decide reselection. Selection swaps the RCU-protected current gateway under the gateway list lock and sends ADD/DEL/CHANGE uevents. DHCP parsing walks Ethernet, optional VLAN, IPv4/IPv6, UDP, and BOOTP/DHCP fields to classify server-bound vs client-bound messages. Out-of-range detection compares the selected gateway route quality with the gateway targeted by a unicast DHCP request.

## Dependencies
Uses hard-interface primary selection, originator/router lookups, neighbor ifinfo metrics, translation-table search, netlink helpers, RCU/krefs/spinlocks, skb pull parsing, VLAN/IP/IPv6/UDP headers, algorithm gateway hooks, and logging/uevents.

## Integration points
Gateway TVLV processing in `gateway_common.c` updates the node list and triggers election checks. Mesh DHCP handling uses `batadv_gw_dhcp_recipient_get()` and `batadv_gw_out_of_range()`. Netlink gateway commands call `batadv_gw_dump()`. Interface removal calls `batadv_gw_check_client_stop()` when the mesh loses gateways.

## Risks
Election correctness depends on algorithm hooks returning referenced nodes and on route metric availability. RCU/kref handling around current gateway and list nodes must stay balanced. DHCP parsing may reallocate skb data and must keep `header_len` consistent. Out-of-range arithmetic on TQ values should be checked for unsigned behavior and stale route data.

## Test/build signals
Runtime signals include gateway ADD/DEL/CHANGE uevents and debug logs for bandwidth changes and selection. Tests should cover gateway add/update/remove, client mode stop, reselection flag behavior, missing route/ifinfo paths, DHCP IPv4/IPv6/VLAN parsing, and stale gateway detection.
