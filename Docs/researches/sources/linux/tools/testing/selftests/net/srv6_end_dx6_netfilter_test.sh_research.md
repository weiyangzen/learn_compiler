# Research: sources/linux/tools/testing/selftests/net/srv6_end_dx6_netfilter_test.sh

## Purpose
`srv6_end_dx6_netfilter_test.sh` tests IPv6 SRv6 `End.DX6` forwarding with lightweight tunnel netfilter hooks enabled. It ensures raw-table rpfilter rules do not incorrectly drop valid SRv6-decapsulated IPv6 traffic.

## Important APIs and Data Structures
Important constants are underlay `IPv6_RT_NETWORK=2001:11`, host prefix `IPv6_HS_NETWORK=cafe`, and locator `fc00`. Functions include `setup_rt_networking`, `setup_rt_netfilter`, `setup_hs`, `setup_vpn_config`, `check_hs_connectivity`, `host_tests`, and `router_netfilter_tests`.

## Control Flow
The script creates two router namespaces, two host namespaces, IPv6 host links, proxy NDP, SRv6 encap routes for remote host /128s, and `End.DX6 nh6 ... dev veth-t100` local SID routes. It validates host connectivity before and after enabling `net.netfilter.nf_hooks_lwtunnel=1` and adding `ip6tables` raw PREROUTING inverted rpfilter drops on both routers.

## Dependencies
It depends on root privileges, `ip`, `ip6tables`, network namespaces, veth devices, IPv6 forwarding, proxy NDP, SRv6 `End.DX6`, rpfilter, and lwtunnel netfilter hook support.

## Integration Points
This test exercises the integration of SRv6 `End.DX6` local action with IPv6 netfilter PREROUTING. It is modeled after the DT6 scenario but focuses on direct nexthop decapsulation rather than VRF lookup.

## Risks
The introductory comments contain a few copy/paste references to `End.DX4` and ARP, while the implemented behavior is IPv6 `End.DX6` with proxy NDP. Missing `ip6tables` support is not checked before use. Namespace cleanup can match unrelated names through a broad pattern.

## Test/Build Signals
Passing output shows host connectivity in both directions before and after netfilter enablement. Non-root or missing `ip` exits skip. Ping or command failures are counted in the final failed test count and nonzero exit.
