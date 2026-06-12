# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_flowtable.sh

## Purpose
`nft_flowtable.sh` tests nftables flowtable offload/fastpath behavior over routed forwarding, NAT, PMTU discovery, DSCP mutation, IPIP/IP6 tunnels, VLAN, bridge, and IPsec tunnel scenarios.

## Important APIs/Data Structures
The default topology is `ns1 -> nsr1 -> nsr2 -> ns2` with asymmetric MTUs and generated random files for bidirectional TCP transfer checks. `nsr1` owns an `inet filter` flowtable `f1`, counters `routed_orig`/`routed_repl`, and NAT rules when enabled. Helper functions generate files, run `socat` transfers, compare outputs, check flow counters, and check DSCP counters in `ns2`.

## Control Flow
After topology setup and baseline pings, the script tests TCP forwarding without PMTU, IPv6 forwarding, NAT with PMTU disabled, DSCP updates at netdev ingress/egress/forward hooks, NAT with PMTU enabled and counter validation, IPIP/IP6 tunnel paths including VLAN tunnel variants, bridge-plus-NAT paths with and without VLAN, and finally IPsec tunnel mode for IPv4 and IPv6. With no CLI arguments, it recursively reruns once with random MTUs and file size.

## Dependencies
It requires `nft`, `socat`, `ip`, veth, IPv6, flowtable support, NAT support, IPIP/IP6 tunnel support for tunnel sections, bridge/VLAN support, XFRM/IPsec support, and sysctl access.

## Integration Points
The script integrates nft flowtable rules with real TCP data transfer verification, NAT rules, route changes, tunnel devices, bridge devices, VLAN devices, and xfrm policies/states.

## Risks
It is long-running and stateful, with many topology mutations and restores. Some sections skip when optional devices are unsupported, while failures in core transfer comparison set `ret=1`. Counter thresholds compare forwarded bytes against file size to infer fastpath use, not hardware offload.

## Test/Build Signals
Pass lines identify each forwarding/NAT/tunnel/IPsec scenario. File mismatches, excessive normal-path counters, failed socat transfers, or nft setup errors print rulesets and return nonzero or skip.
