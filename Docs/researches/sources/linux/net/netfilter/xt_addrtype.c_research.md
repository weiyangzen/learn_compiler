# Research: sources/linux/net/netfilter/xt_addrtype.c

## Purpose
`xt_addrtype.c` implements the `addrtype` match, checking whether IPv4 or IPv6 source/destination addresses have configured routing/address types.

## Important APIs/Data Structures
Revision 0 uses `struct xt_addrtype_info`; revision 1 uses `struct xt_addrtype_info_v1` with flags for inversion and input/output interface limits. IPv4 classification uses `inet_dev_addr_type()`. IPv6 classification combines `ipv6_addr_type()`, `nf_ipv6_chk_addr()`, `nf_ip6_route()`, and route flags.

## Control Flow
Runtime checks source and/or destination masks and applies inversion. Revision 1 optionally limits lookup to the incoming or outgoing interface; IPv6 dispatches through separate helpers. Hook validation rejects output-interface limits in prerouting/input and input-interface limits in postrouting/output. IPv6 checkentry rejects unsupported BLACKHOLE, PROHIBIT-or-higher, and BROADCAST address-type masks.

## Dependencies
The file depends on x_tables, IPv4 route/address type helpers, optional IPv6 routing and fib helpers, and netdevice context from xt action params.

## Integration Points
It registers IPv4 revision 0, IPv4 revision 1, and optional IPv6 revision 1 `addrtype` matches.

## Risks
Interface-limited lookup semantics depend on the hook; invalid combinations are rejected separately from match-time logic. IPv6 supports fewer address-type masks than IPv4. Route lookup failures are treated as unreachable.

## Test/Build Signals
Build with and without IPv6 iptables. Test source/destination masks, inversion, interface-limit flags at valid/invalid hooks, local/anycast/unreachable IPv6 cases, and unsupported IPv6 masks.
