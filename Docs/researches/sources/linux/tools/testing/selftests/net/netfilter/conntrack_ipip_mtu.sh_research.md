# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_ipip_mtu.sh

## Purpose
`conntrack_ipip_mtu.sh` verifies that conntrack reassembly does not break delivery of fragmented UDP traffic through an IPIP tunnel with constrained WAN MTU.

## Important APIs/Data Structures
The topology has routers `r_a`, `r_b`, WAN router `r_w`, and clients `c_a`, `c_b`. Routers use `ipip0` tunnels over a WAN link with MTU `1400`; client subnets are `192.168.10.0/24` and `192.168.20.0/24`. `test_path()` sends three 1400-byte UDP datagrams and expects one 1400-byte receive due to listener timing.

## Control Flow
The script builds both IPIP endpoints, client routes, WAN routes, forwarding sysctls, and MTUs. It first calls `test_path "without"` before conntrack rules, then adds an iptables conntrack match on router A's FORWARD chain and calls `test_path "with"`.

## Dependencies
It requires `iptables`, `socat`, `ip`, IPIP tunnel support, veth namespaces, and IPv4 forwarding.

## Integration Points
The test targets the interaction between IPv4 fragmentation, IPIP tunnel PMTU, and conntrack-triggered reassembly on router A.

## Risks
The receive-byte expectation is tied to socat/listener behavior and the script's three-send loop. Tunnel creation can skip on kernels without IPIP support.

## Test/Build Signals
`OK: PMTU ... connection tracking` indicates the expected byte count. A mismatch prints the observed byte count and exits `1`.
