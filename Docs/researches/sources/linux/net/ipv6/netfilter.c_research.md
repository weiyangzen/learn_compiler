# Research: sources/linux/net/ipv6/netfilter.c

## Purpose
`netfilter.c` contains IPv6-specific helper functions used by netfilter core and bridge-netfilter paths. It reroutes modified IPv6 packets, performs route lookup for netfilter consumers, and fragments bridged IPv6 packets while preserving bridge metadata.

## Important APIs/Data Structures
The exported APIs are `ip6_route_me_harder`, `__nf_ip6_route`, and `br_ip6_fragment`. The code uses `struct flowi6`, `struct flow_keys`, `struct dst_entry`, `struct nf_bridge_frag_data`, and IPv6 fragmentation helpers such as `ip6_find_1stfragopt`, `ip6_fraglist_init`, `ip6_frag_next`, and `ipv6_select_ident`.

## Control Flow
`ip6_route_me_harder` builds a flow from the current IPv6 header, mark, uid, l3mdev, and optionally socket-bound interface. It performs `ip6_route_output`, replaces the skb dst, optionally performs XFRM lookup if the skb has not already been transformed, and expands headroom for the new output device. `__nf_ip6_route` wraps route output and uses a fake bound socket when strict interface lookup is requested. `br_ip6_fragment` finds the first fragment option position, validates `frag_max_size`, selects an ID, fixes partial checksums, then uses either a frag-list fast path or linear slow path to emit fragments through a caller-supplied output callback.

## Dependencies
Dependencies include IPv6 routing, addrconf stats, XFRM, netfilter queue/bridge helpers, IPv6 defragmentation declarations, and bridge private skb control data.

## Integration Points
Netfilter NAT/mangle targets can call `ip6_route_me_harder` after changing addresses or marks. Generic netfilter route users call `__nf_ip6_route`. Bridge netfilter calls `br_ip6_fragment` when an IPv6 skb must be fragmented before bridge output.

## Risks
Route recalculation must account for link-local and multicast strict output-interface rules. XFRM lookup can replace dst references and return pointer-encoded errors. Fragmentation has several blackhole paths that intentionally free the skb and return zero, so callers may not see an error even when the packet is dropped.

## Test/Build Signals
Build signals are exported symbols and conditional XFRM compilation. Runtime signals include `IPSTATS_MIB_OUTNOROUTES` increments on failed reroute, successful headroom expansion after route changes, and bridged IPv6 fragmented output preserving delivery timestamps.
