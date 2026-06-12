# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_tproxy_udp.sh

## Purpose
This shell selftest validates nftables transparent proxying for UDP over IPv4 and IPv6 in forwarded traffic. It checks that selected traffic to `ns2` is intercepted while traffic to `ns3` and locally-originated router traffic remain unproxied.

## Important APIs/Data Structures
The topology is shared with the TCP tproxy test: `nsrouter` links to `ns1`, `ns2`, and `ns3`. `test_tproxy_udp_forward()` derives protocol-specific addresses, installs a prerouting nft `tproxy` rule for UDP destination port `8080`, adds a fwmark policy rule and local route, and launches `socat` UDP listeners.

## Control Flow
The script sets up namespaces, routes, and forwarding sysctls, then confirms baseline ping. For each address family, it marks traffic to `ns2:8080`, routes it locally to the transparent UDP proxy on port `12345`, and checks four request paths. `ns1 -> ns2` should receive the proxied echo payload, while `ns1 -> ns3`, `nsrouter -> ns2`, and `nsrouter -> ns3` should receive backend responses.

## Dependencies
It sources `lib.sh` and requires `nft`, `socat`, `ip`, `ping`, `ss`, network namespaces, veth devices, nft tproxy support, transparent UDP sockets, and policy routing.

## Integration Points
The test ties nft `tproxy`, mark-based policy routing, transparent UDP socket binding, and namespace route forwarding together. It complements the TCP tproxy script by covering UDP-specific socket behavior and source-port handling.

## Risks
UDP timing is slower and less connection-oriented, so the script uses a longer timeout. Transparent `socat` options and source port reuse can vary by version. Failed cleanup of mark rules or local routes would affect later cases.

## Test/Build Signals
Per-path `PASS` or `ERROR` messages indicate behavior. Final exit status is `ret`, set on any mismatched response. No compile step is required.
