# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_tproxy_tcp.sh

## Purpose
This shell selftest validates nftables transparent proxying for TCP over IPv4 and IPv6. It distinguishes proxied traffic from normal server responses in both forwarded and locally-originated router traffic.

## Important APIs/Data Structures
The topology uses `nsrouter` connected to `ns1`, `ns2`, and `ns3`. `test_tproxy()` builds protocol-specific nft rules, policy routing rules (`fwmark 1 table 100`), and local routes for the proxied destination. It uses a transparent `socat` listener on port `12345` as an echo proxy and `socat` servers on `ns2`/`ns3` port `8080`.

## Control Flow
The script creates the routed topology, enables IPv4/IPv6 forwarding, and verifies baseline ping reachability. `test_tproxy()` installs either prerouting-only rules for forwarded traffic or prerouting plus route-output marking for local traffic. It then sends four requests: `ns1 -> ns2`, `ns1 -> ns3`, `nsrouter -> ns2`, and `nsrouter -> ns3`, comparing replies against expected proxied echo text or backend `PONG_NS#` text.

## Dependencies
It sources `lib.sh` and requires `nft`, `socat`, `ip`, `ping`, `ss`, transparent socket support, nft `tproxy`, policy routing, network namespaces, and veth devices.

## Integration Points
The script exercises the interaction between nft tproxy statements, packet marks, route hooks, local routing tables, transparent sockets, and regular namespace routing.

## Risks
Transparent proxying requires kernel and socket support plus appropriate privileges. The script notes a `socat` 1.8.0 family-binding issue and forces IPv4/IPv6 flags. Listener timing and policy route cleanup are important to avoid cross-test contamination.

## Test/Build Signals
Each connection path prints a `PASS` or `ERROR` line. `test_ipv4_tcp_forward`, `test_ipv4_tcp_local`, `test_ipv6_tcp_forward`, and `test_ipv6_tcp_local` all contribute to the final `ret` exit status.
