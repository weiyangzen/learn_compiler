# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_icmp_related.sh

## Purpose
`conntrack_icmp_related.sh` verifies that ICMP/ICMPv6 PMTU errors and redirects are classified as `ct state related`, including when NAT masquerade is applied to the original ICMP echo flow.

## Important APIs/Data Structures
The topology is `nsclient1 -> nsrouter1 -> nsrouter2 -> nsclient2`, with the router2/client2 link MTU set to `1280`. nftables counters named `unknown`, `related`, `new`, `established`, `redir4`, and `redir6` are used as assertions.

## Control Flow
The script configures IPv4/IPv6 routing and forwarding, installs nftables filter rules in all namespaces, adds IPv4 and IPv6 masquerade on router1, validates baseline pings, then sends oversized pings that should fail with PMTU errors and increment `related` counters. It later adds bad routes to trigger ICMP redirects and checks redirect counters.

## Dependencies
It requires `nft`, `ip`, ping/ping6, veth namespaces, IPv4/IPv6 forwarding, and NAT support.

## Integration Points
The test spans conntrack, NAT error rewriting, PMTU generation, and nftables counter inspection across all four namespaces.

## Risks
Expected byte counts are exact and can be sensitive to packet formatting changes. PMTU and redirect behavior depends on routing/sysctl defaults in the isolated namespaces.

## Test/Build Signals
Pass messages include `PASS: icmp mtu error had RELATED state` and `PASS: icmp redirects had RELATED state`. Counter mismatches print the offending nft counter and set `ret=1`.
