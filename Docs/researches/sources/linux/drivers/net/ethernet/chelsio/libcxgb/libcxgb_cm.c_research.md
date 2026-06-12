# Research: sources/linux/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.c

## Purpose
This file provides Chelsio common connection-management helpers for parsing passive accept CPLs and finding IPv4/IPv6 routes that egress through adapter-owned interfaces.

## Important APIs/Data Structures
- `cxgb_get_4tuple()` extracts local/peer IP addresses and ports from `cpl_pass_accept_req`, handling T5 and T6 header-length encodings.
- `cxgb_find_route()` builds an IPv4 TCP flow and verifies the neighbour egress device is owned by the Chelsio low-level device or is loopback.
- `cxgb_find_route6()` builds an IPv6 flow, handles link-local scope IDs, and verifies the egress device.
- `cxgb_our_interface()` normalizes a device through a caller-provided `get_real_dev()` function before comparing against `lldi->ports[]`.

## Control Flow
Tuple extraction computes Ethernet and IP header offsets from the CPL header, inspects IP version, copies addresses, and returns TCP ports. Route lookup performs kernel route resolution, neighbour/device validation, and releases route/neighbour references on rejection.

## Dependencies
The file depends on Linux IPv4/IPv6 route APIs, neighbour lookup, TCP/IP headers, ECN masks, and Chelsio `cxgb4_lld_info`/CPL definitions.

## Integration Points
Chelsio offload drivers can use these helpers to validate that a connection belongs on a Chelsio adapter before taking ownership. The functions are exported with `EXPORT_SYMBOL`.

## Risks
Reference handling is important: failed neighbour lookup in `cxgb_find_route()` currently returns without releasing the route, so callers and future edits need careful leak review. IPv6 egress validation uses `ip6_dst_idev(dst)->dev`, which assumes the destination has a valid inet6 device. Header offset parsing must match chip version.

## Test/Build Signals
Tests should cover IPv4 and IPv6 passive accept parsing, VLAN real-device normalization through the supplied callback, link-local IPv6 scope handling, and rejection of routes not owned by the Chelsio adapter.
