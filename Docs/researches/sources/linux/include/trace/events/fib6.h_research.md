# Research: sources/linux/include/trace/events/fib6.h

## Purpose
This header defines the IPv6 `fib6` trace system for IPv6 route table lookups. It records flow keys, table identity, selected nexthop/device/gateway, route type derived error, and lookup flags.

## Important APIs/data structures
The `fib6_table_lookup` tracepoint accepts `const struct net *`, `const struct fib6_result *`, `struct fib6_table *`, and `const struct flowi6 *`. It stores table ID, error via `ip6_rt_type_to_error(res->fib6_type)`, interface indexes, flow label, traffic class, scope, flags, IPv6 source/destination addresses, optional TCP/UDP ports, protocol, route type field storage, device name, and IPv6 gateway.

## Control flow
`TP_fast_assign` snapshots table and flow fields, converts the flow label to host order, derives traffic class with `ip6_tclass()`, and copies source/destination addresses. Ports are only stored for TCP or UDP. The device name is copied from `res->nh->fib_nh_dev` when available; otherwise it is `"-"`. Gateway output is set to the any address for the null route, or to the nexthop gateway when a nexthop is present.

## Dependencies
The header includes `<linux/in6.h>`, `<net/flow.h>`, `<net/ip6_fib.h>`, and `<linux/tracepoint.h>`. It depends on IPv6 FIB result structures, `flowi6_get_flowlabel()`, `ip6_tclass()`, `ip6_rt_type_to_error()`, `in6addr_any`, protocol constants, `IFNAMSIZ`, and IPv6 trace formatting.

## Integration points
IPv6 route lookup paths emit this event under `fib6`. It supports debugging IPv6 policy/route resolution, gateway choice, device selection, and route-type failures.

## Risks
The event describes the result passed to it, not the full decision tree. `res`, `table`, `flp`, and `net` must remain valid through assignment. The `rt_type` field is declared in the entry but the visible assignment path focuses on derived error, so consumers should rely on printed error/result fields rather than assuming all route metadata is populated.

## Test/build signals
Compilation validates IPv6 FIB struct and helper availability. Runtime signals include enabling `fib6:fib6_table_lookup` while testing IPv6 TCP, UDP, ICMPv6, default routes, gateway routes, local/null routes, and lookup failure paths.
