# Research: sources/linux/net/ipv6/xfrm6_output.c

## Purpose
Provides common IPv6 XFRM outbound handling: local PMTU/error reporting, packet-too-big decisions for tunnel mode, fragmentation before XFRM output, and postrouting netfilter integration.

## Important APIs/Data Structures
- `xfrm6_local_rxpmtu()` reports local PMTU updates using the socket bound device and IPv6 destination.
- `xfrm6_local_error()` reports EMSGSIZE errors for outer or inner IPv6 headers.
- `xfrm6_output()` is the public outbound hook that runs conditional IPv6 postrouting netfilter and then `__xfrm6_output()`.
- `__xfrm6_output()` decides whether to fragment, error, or pass directly to `xfrm_output()`.

## Control Flow
`xfrm6_output()` enters `NF_INET_POST_ROUTING` unless the skb was already rerouted. The internal path bypasses to normal `dst_output()` if netfilter has removed the XFRM destination. For tunnel-mode states it obtains the effective MTU, checks non-GSO packet length, reports local RX PMTU when dont-fragment policy requires it, allows already-fragmented ESP/AH packets through by setting `ignore_df`, reports EMSGSIZE to the socket when appropriate, or fragments through `ip6_fragment()` before finishing with `xfrm_output()`. Non-tunnel-mode packets skip fragmentation logic and go straight to XFRM output.

## Dependencies
Depends on IPv6 routing/destination helpers, IPv6 fragmentation, ICMPv6/local error reporting, netfilter IPv6 hooks, and generic XFRM output.

## Integration Points
Used by the IPv6 XFRM state AF info in `xfrm6_state.c`. Invokes `xfrm_output()` for transform processing and interacts with `dst_output()` for netfilter reroute cases. Local error paths feed IPv6 socket PMTU/error mechanisms.

## Risks
MTU decisions differ for IPv6, encapsulated, GSO, and tunnel-mode packets. Incorrect `ignore_df` or fragment decisions can either drop valid IPsec traffic or emit oversized packets. The netfilter reroute path depends on `IP6SKB_REROUTED` to avoid repeated postrouting hook traversal.

## Test/Build Signals
Build signal is IPv6 XFRM enabled with netfilter optional. Runtime signals include outbound IPv6 IPsec tunnel traffic around MTU boundaries, GSO versus non-GSO behavior, PMTU/EMSGSIZE delivery to sockets, and postrouting netfilter reroute cases.
