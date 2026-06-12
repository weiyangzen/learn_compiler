# Research: sources/linux/tools/testing/selftests/net/srv6_end_dx4_netfilter_test.sh

## Purpose
`srv6_end_dx4_netfilter_test.sh` tests IPv4 SRv6 `End.DX4` forwarding when lightweight tunnel packets traverse netfilter hooks. It verifies that enabling `net.netfilter.nf_hooks_lwtunnel` and adding raw-table rpfilter rules does not break the VPN path.

## Important APIs and Data Structures
Constants define underlay `IPv6_RT_NETWORK=2001:11`, host network `10.0.0`, and SID locator `fc00`. Functions include `setup_rt_networking`, `setup_rt_netfilter`, `setup_hs`, `setup_vpn_config`, `check_hs_connectivity`, `host_tests`, and `router_netfilter_tests`.

## Control Flow
The script creates two router namespaces connected by veth, two host namespaces, IPv4 access links, proxy ARP, SRv6 encap routes, and `End.DX4 nh4 ... dev veth-t100` local SID routes. It first checks host-to-host IPv4 connectivity, then enables lwtunnel netfilter hooks and installs `iptables -t raw PREROUTING -m rpfilter --invert -j DROP` on both routers before repeating the connectivity checks.

## Dependencies
It depends on root privileges, `ip`, network namespaces, veth devices, IPv4/IPv6 forwarding, proxy ARP, SRv6 `End.DX4`, `iptables`, `rpfilter`, and `net.netfilter.nf_hooks_lwtunnel`.

## Integration Points
The script uses iproute2 for SRv6 control-plane setup and iptables for netfilter validation. It tests the interaction between SRv6 decapsulation/forwarding and netfilter PREROUTING processing.

## Risks
The cleanup namespace pattern `grep -E 'rt-*|hs-*'` is broad and could match unrelated namespaces with similar names. Missing iptables or rpfilter support is not preflight-checked, so failures appear during the netfilter phase. The test has no VRFs despite tenant wording; it validates one tenant path.

## Test/Build Signals
Success prints two connectivity sections with `[ OK ]` for both directions and exits `0`. Missing root or `ip` skips. Any failed setup or ping expectation sets `ret=1`.
