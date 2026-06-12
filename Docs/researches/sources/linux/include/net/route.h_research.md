# Research: sources/linux/include/net/route.h

## Purpose
Declares IPv4 route cache/destination structures and helper APIs for output lookup, PMTU/redirect handling, route allocation, flow initialization, and nexthop neighbor resolution.

## Important APIs/Data Structures
`struct rtable`, route scope/TOS helpers, `ip_route_output_key_hash`, `ip_route_output_flow`, blackhole route creation, local-deliver drop helpers, PMTU/redirect functions, `rt_dst_alloc`, `ip_route_connect`, `ip_route_newports`, and gateway neighbor helpers.

Source inventory: 17 structs, 4 enums, 0 callback typedefs, 1 macros, and 48 function declarations or inline helpers. Representative structs: `ip_tunnel_info`, `fib_nh`, `fib_info`, `uncached_list`, `rtable`, `dst_entry`, `in6_addr`, `ip_rt_acct`, plus 9 more. Representative enums: `skb_drop_reason`. Representative macros: `dst_rtable`. Representative functions/helpers: `ip_sock_rt_scope`, `ip_sock_rt_tos`, `READ_ONCE`, `skb_rtable`, `dst_rtable`, `rt_is_input_route`, `rt_is_output_route`, `rt_nexthop`, `ip_rt_init`, `rt_cache_flush`, plus 38 more.

## Control Flow
Callers initialize a `flowi4`, perform route lookup, receive an `rtable` destination, use helpers for input/output classification and nexthop selection, update PMTU or redirects, and release routes through destination put helpers.

## Dependencies
The header includes `<net/dst.h>`, `<net/inetpeer.h>`, `<net/flow.h>`, `<net/inet_sock.h>`, `<net/ip_fib.h>`, `<net/arp.h>`, `<net/ndisc.h>`, `<net/inet_dscp.h>`, `<net/sock.h>`, `<linux/in_route.h>`, `<linux/rtnetlink.h>`, `<linux/rcupdate.h>`, plus 4 more. Its include guard is `_ROUTE_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`.

## Integration Points
Central IPv4 routing contract for inet sockets, tunnels, FIB, nexthop code, neighbor lookup, multicast events, route ioctl, and transport connect flows.

## Risks
Flow key initialization, RCU lookup variants, route reference ownership, TOS-to-priority mapping, and blackhole/drop reason paths are packet-path critical.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/route.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
