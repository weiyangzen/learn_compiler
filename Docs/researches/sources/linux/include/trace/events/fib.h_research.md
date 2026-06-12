# Research: sources/linux/include/trace/events/fib.h

## Purpose
This header defines the IPv4 `fib` trace system for route table lookups. The single event records input flow keys, selected nexthop data, and lookup error status.

## Important APIs/data structures
The `fib_table_lookup` tracepoint accepts a table ID, `const struct flowi4 *`, optional `const struct fib_nh_common *`, and an error code. It stores table ID, error, output/input interface indexes, protocol, TOS derived from DSCP, scope, flags, IPv4 source/destination addresses, optional TCP/UDP ports, selected device name, IPv4 gateway, and IPv6 gateway storage for nexthops that carry IPv6 gateway data.

## Control flow
`TP_fast_assign` copies fields from `flowi4`, converts DSCP to the IPv4 TOS/DS field, and conditionally records source/destination ports only for TCP and UDP. If a nexthop is present, it copies the nexthop device name and gateway according to `nhc_gw_family`; otherwise it uses `"-"` and zero/any gateway values. `TP_printk` formats a route-style line showing flow, device, gateways, and error.

## Dependencies
The header includes `<linux/skbuff.h>`, `<linux/netdevice.h>`, `<net/flow.h>`, `<net/inet_dscp.h>`, `<net/ip_fib.h>`, and `<linux/tracepoint.h>`. It depends on `IFNAMSIZ`, `IPPROTO_TCP`, `IPPROTO_UDP`, `AF_INET`, `AF_INET6`, `in6addr_any`, `strscpy()`, and `%pI4/%pI6c` address formatting.

## Integration points
IPv4 FIB lookup code can call this tracepoint after lookup resolution to expose routing decisions. It integrates with networking diagnostics for policy routing, nexthop selection, gateway selection, and lookup failure investigation.

## Risks
The event only records the final supplied nexthop and error; it does not show all candidate routes or rules. It assumes `flowi4` is valid and that the optional `nhc` contents are stable during assignment. DSCP/TOS interpretation depends on current network stack conventions.

## Test/build signals
Compile networking with IPv4 FIB tracing to validate flow/nexthop fields. Runtime checks can enable `fib:fib_table_lookup` while issuing IPv4 traffic across TCP, UDP, and non-TCP/UDP protocols, with and without gateways, and through failure cases such as unreachable routes.
