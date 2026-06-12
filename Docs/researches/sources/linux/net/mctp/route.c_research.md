# Research: sources/linux/net/mctp/route.c

## Purpose
`route.c` implements MCTP routing, packet input/output, fragmentation/reassembly, tag key allocation and lookup, gateway route resolution, netlink route management, packet-type registration, and per-net namespace MCTP route state.

## Important APIs/Data Structures
- Public route/tag APIs: `mctp_default_net()`, `mctp_default_net_set()`, `mctp_alloc_local_tag()`, `mctp_dst_from_extaddr()`, `mctp_dst_release()`, `mctp_route_lookup()`, `mctp_local_output()`, `mctp_route_add_local()`, `mctp_route_remove_local()`, `mctp_route_remove_dev()`, `mctp_routes_init()`, and `mctp_routes_exit()`.
- `struct mctp_route` entries represent direct or gateway routes, EID ranges, optional MTU constraints, output callbacks, and refcounts.
- `struct mctp_dst` captures resolved output destination: device, nexthop, source EID, MTU, optional direct hardware address, and output callback.
- `struct mctp_sk_key` tracks tag ownership, reassembly state, socket association, expiry, and optional flow-device binding.

## Control Flow
- Incoming ETH_P_MCTP packets are validated by `mctp_pkttype_receive()`, associated with an MCTP network id, route looked up by destination EID, and passed to `mctp_dst_input()` for local delivery or to output for forwarding.
- Local input checks version/header/type, finds an existing tag key or socket bind, handles single-packet delivery, creates reassembly keys for fragmented messages, validates sequence order, and completes delivery on EOM.
- Local output allocates or looks up locally owned tags when requested, pushes an MCTP header, then calls `mctp_do_fragment_route()` to either send one skb or split by MTU with sequence/SOM/EOM flags.
- Route lookup follows gateway routes up to a fixed depth, accumulating the smallest route MTU and requiring a source EID for gateway-routed final output.
- Netlink handlers parse route add/delete/dump requests and maintain the per-netns RCU route list.

## Dependencies
- Uses skb, netdevice packet type, rtnetlink, pernet operations, RCU lists, hash lists, spinlocks, timers, and trace events.
- Depends on `device.c` for `mctp_dev` refs/key device binding and on `neigh.c` for output hardware address resolution.
- Optional `CONFIG_MCTP_FLOWS` uses SKB extensions to attach flow keys to transmitted packets.
- Optionally includes `test/route-test.c`.

## Integration Points
- `af_mctp.c` calls route lookup/direct destination setup/local output from socket send paths and uses tag allocation APIs for ioctls.
- `device.c` adds/removes local routes for assigned EIDs and removes all direct routes during device teardown.
- Netdevice receive path reaches this file through `dev_add_pack()` registration.

## Risks
- Tag matching intentionally supports wildcard local/peer EIDs; conflict detection must remain consistent with lookup behavior.
- Reassembly owns skbs across key lifetimes; clone handling, delivery failure, and timeout cleanup are high-risk memory paths.
- Gateway route loops are bounded by depth, not detected structurally; bad route graphs fail only after max depth.
- Output callbacks consume skbs on both success and failure, so callers must not reuse skbs after output.
- Netns exit releases route refs under RCU iteration; lifetime assumptions are important.

## Test/Build Signals
- KUnit `mctp-route` suite covers fragmentation, RX validation, local delivery, reassembly, key matching, multiple nets, failure cleanup, flow extensions, gateway lookup/MTU/output, bind lookup, and no-source-EID cases.
- Runtime route management is visible through RTM_NEWROUTE/DELROUTE/GETROUTE.
