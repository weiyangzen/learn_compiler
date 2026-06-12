# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_clash.sh

## Purpose
`conntrack_clash.sh` exercises conntrack tuple clash resolution with and without NAT. It attempts to create concurrent UDP flows that collide in conntrack insertion and checks whether clash resolution counters show activity.

## Important APIs/Data Structures
The script uses namespaces `nsclient1`, `nsclient2`, and `nsrouter`, UDP destination port `22111`, nftables DNAT through `numgen random mod 3 map`, `socat` UDP echo servers, and the generated `./udpclash` helper.

## Control Flow
It installs a DNAT load-balancing ruleset in the router, creates a two-client routed topology, verifies pings, starts three UDP servers, and runs the clash test from client1 through NAT. It then installs a simple conntrack-enabling ruleset in client2 and runs a loopback clash test without NAT. Each clash test retries up to ten times because the race may not trigger deterministically.

## Dependencies
It requires `nft`, `conntrack`, `socat`, `ip`, namespace/veth support, and `udpclash` built by the netfilter selftest Makefile.

## Integration Points
The test integrates nftables NAT, conntrack statistics from `conntrack -S`, and external UDP traffic generation. It uses `ksft_xfail` when the race does not trigger.

## Risks
The core condition is timing-dependent; sequential packet processing can avoid the collision and produce an expected xfail. It treats lack of sufficient UDP replies as informational if conntrack statistics still prove clash resolution.

## Test/Build Signals
Pass lines include `PASS: clash resolution test ... on attempt N`. If no clash resolution is observed in any mode, the script exits with `ksft_xfail` unless another hard error occurred.
