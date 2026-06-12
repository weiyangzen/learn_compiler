# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/tunnel_conf.c

## Purpose
This file manages NFP Flower tunnel configuration outside normal flow add/delete messages. It handles tunnel endpoint IP lists, tunnel MAC offload indices, neighbour and route resolution, keep-alive messages, pre-tunnel rule messages, and netevent-driven neighbour updates for IPv4 and IPv6 tunnels.

## Important APIs/Data Structures
- Firmware payloads include `nfp_tun_active_tuns`, `nfp_tun_active_tuns_v6`, `nfp_tun_req_route_ipv4`, `nfp_tun_req_route_ipv6`, `nfp_tun_ipv4_addr`, `nfp_tun_ipv6_addr`, `nfp_tun_mac_addr_offload`, and `nfp_tun_pre_tun_rule`.
- Host tracking structures include `nfp_offloaded_route`, `nfp_ipv4_addr_entry`, `nfp_tun_offloaded_mac`, `nfp_neigh_update_work`, `nfp_neigh_entry`, and pre-tunnel `nfp_predt_entry` relationships.
- Public APIs include keep-alive handlers, route request handlers, IPv4/IPv6 endpoint add/delete helpers, MAC event handling, pre-tunnel flow transmit/delete helpers, and `nfp_tunnel_config_start()`/`nfp_tunnel_config_stop()`.

## Control Flow
- Keep-alive handlers validate firmware payload length/count, look up the reported egress netdev, find the neighbour entry, and refresh it with `neigh_event_send()`.
- Route request handlers perform namespace-local IPv4 or IPv6 route lookup from the ingress port, obtain a neighbour, and call `nfp_tun_write_neigh()` with override enabled.
- Neighbour netevents allocate high-priority work. The worker derives flow source/destination addresses, then `nfp_tun_write_neigh()` adds, updates, deletes, links, or unlinks neighbour table entries and transmits neighbour control messages.
- Tunnel endpoint address helpers maintain refcounted IPv4/IPv6 lists and rewrite the full firmware endpoint list on changes.
- MAC offload handles representor, non-representor, bridge, and shared-MAC cases, assigning physical or global indices and sending add/delete/mod control messages.
- Pre-tunnel add/delete sends `NFP_FLOWER_CMSG_TYPE_PRE_TUN_RULE` messages and tracks the rule count limit.

## Dependencies
- Includes Linux etherdevice, inetdevice, netevent, IDR/IDA, dst metadata, ARP, neighbour, IPv6, route, and netdevice APIs.
- Depends on `cmsg.h`, `main.h`, NFP representor/net headers, Flower LAG helpers, `nfp_flower_get_port_id_from_netdev()`, and `nfp_flower_is_supported_bridge()`.
- Uses Flower firmware feature flags to trim neighbour payload fields when DECAP_V2 or tunnel-neighbour-LAG support is absent.

## Integration Points
- `match.c` calls IPv4/IPv6 endpoint add helpers when compiling tunnel matches, and `offload.c` releases those references on delete.
- `offload.c` uses pre-tunnel add/delete and DECAP_V2 predt/neighbour linkage for decap pre-tunnel flows.
- Netdevice notifier events call `nfp_tunnel_mac_event_handler()` to keep firmware MAC tables aligned with interface state and bridge membership.
- Firmware control-message receive paths call keep-alive and route request handlers.

## Risks
- `nfp_tunnel_request_route_v4()` and `_v6()` call `dev_put(netdev)` even on paths where `netdev` may be null after failed lookup, which is a fragile error path to inspect in the wider kernel context.
- IPv4 endpoint firmware list limit is 32 and IPv6 limit is 4; excess endpoints log warnings and may not be offloaded.
- MAC index transitions for shared MACs, bridge ports, and LAG ports are subtle. Refcount or list mistakes can leave firmware using stale indices.
- Neighbour/pre-tunnel linking is protected by `predt_lock`; missing the lock can race host-context updates and list membership.
- Feature-dependent payload shortening in `nfp_flower_xmit_tun_conf()` must match firmware expectations exactly.

## Test/Build Signals
- Runtime signals include successful tunnel flow add/delete, firmware route requests resolving to neighbour messages, keep-alive refreshes, MAC offload messages on NETDEV_UP/DOWN/CHANGEADDR/CHANGEUPPER, and pre-tunnel rule programming.
- Negative signals include "route not found", "IPv4 offload exceeds limit", "Too many IPv6 tunnel endpoint addresses", "Neighbour configuration failed", and MAC offload warning messages.
- Build signals require IPv4-only and IPv6-enabled configurations because several paths are guarded by `CONFIG_INET` and `CONFIG_IPV6`.
