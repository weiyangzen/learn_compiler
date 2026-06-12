# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_vrf.sh

## Purpose
`conntrack_vrf.sh` tests conntrack and NAT behavior when packets traverse VRF hooks twice with different apparent input/output interfaces. It covers conntrack zone assignment on ingress and masquerade on VRF and lower devices.

## Important APIs/Data Structures
The test uses namespaces `ns0` and `ns1`, a VRF device `tvrf` with table `9876`, veth `veth0`, IPv4 addresses `172.30.30.1/30` and `172.30.30.2/30`, nftables raw and NAT chains, `conntrack`, `socat`, and optional `tc` qdisc changes.

## Control Flow
After building the VRF topology and starting a TCP listener, `test_ct_zone_in()` installs raw prerouting/output zone rules and checks an ICMP entry lands in zone 1, not zone 2. `test_masquerade_vrf()` tests masquerade when output is initially the VRF device under default and `pfifo` qdiscs. `test_masquerade_veth()` tests masquerade matching the lower veth on the second hook pass.

## Dependencies
It requires `nft`, `conntrack`, `socat`, `ip vrf`, VRF kernel support, veth, and optionally `tc` for the non-default qdisc variant.

## Integration Points
The script directly exercises nftables hook semantics around VRF driver reinjection and conntrack state preservation/reset behavior.

## Risks
VRF behavior is subtle: counters and conntrack zones depend on hook order and interface naming. The script kills namespace processes during cleanup and assumes the listener is ready via `ss`.

## Test/Build Signals
Pass/fail messages are printed for zone placement and each masquerade variant. Any failed connect or unexpected counter sets `ret=1`.
