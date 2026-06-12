# Research: sources/linux/tools/net/ynl/tests/rt-route.c

## Purpose

`rt-route.c` validates generated route-family bindings by dumping routes and confirming connected IPv4 and IPv6 routes created by setup.

## Important APIs and Data Structures

The fixture owns an rt-route YNL socket. It uses `rt_route_getroute_req_dump_alloc()`, `rt_route_getroute_dump()`, generated free helpers, `struct rt_route_getroute_rsp`, route header fields, `dst` and `gateway` binary attributes, `inet_pton()`, `inet_ntop()`, and `if_indextoname()`.

## Control Flow

Setup opens `ynl_rt_route_family`. The `dump` test prepares expected connected route prefixes `192.168.1.0/24` and `2001:db8::/64`, dumps routes, skips local-table entries during matching, prints route details, and asserts both expected prefixes are found.

## Dependencies

The file depends on libynl, `rt-route-user.h`, kselftest harness, address conversion APIs, route constants, and interface-name lookup.

## Integration Points

`rt-route.sh` uses shared netdevsim setup to configure `nsim0` with addresses that create the connected routes this test verifies.

## Risks

The test assumes route table behavior from address assignment. It filters `RT_TABLE_LOCAL`, so changes in route table placement or prefix handling can alter results.

## Test and Build Signals

Good signals are socket creation, non-null and non-empty dump, printed non-local routes, and both expected connected prefixes found.
