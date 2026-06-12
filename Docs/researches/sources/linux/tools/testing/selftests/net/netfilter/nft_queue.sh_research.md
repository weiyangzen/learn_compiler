# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_queue.sh

## Purpose
This shell selftest exercises nftables `queue`/NFQUEUE behavior across hooks, queue numbers, requeueing, bypass semantics, local and forwarded TCP, SCTP, UDP NAT races, UDP GRO with conntrack, stress conditions, VRF output, and queue listener removal.

## Important APIs/Data Structures
The topology uses namespaces `ns1`, `ns2`, `ns3`, and `nsrouter`, with three routed veth links. `load_ruleset()` installs queue statements in prerouting, input, forward, output, and postrouting chains. `load_counter_ruleset()` inserts intermediate base chains to validate reinjection order. Helpers include `nf_queue_wait()`, `test_queue()`, `wait_and_check_retval()`, `check_output_files()`, and protocol-specific listener readiness checks.

## Control Flow
After topology setup and forwarding sysctls, the script first verifies queue bypass and no-listener blackhole behavior. It starts `./nf_queue` listeners and counts queued ICMP/ICMPv6 packets through all hooks. It then runs bulk TCP, SCTP, and UDP flows through selected queue numbers, compares transmitted files, tests requeueing, checks UDP NAT race distribution, verifies UDP GRO skb conntrack state after userspace queueing, and finishes with stress and queue-removal taint checks.

## Dependencies
It sources `lib.sh` and requires `nft`, `socat`, `ip`, `ping`, `ss`, `dd`, `cmp`, `diff`, `conntrack`, `ethtool`, and companion binaries such as `nf_queue` and `connect_close`. Kernel support must include nfnetlink_queue, nftables, SCTP, VRF, UDP GRO forwarding, conntrack, and network namespaces.

## Integration Points
This script is a central integration test between nftables queue statements, the userspace NFQUEUE helper, conntrack, segmentation/GRO paths, and namespace routing. It expects helper binaries in the current selftest directory.

## Risks
It is resource- and timing-heavy. Large sparse files, multiple background listeners, exact queue counts, `timeout`, and kernel taint checks can all affect results. Optional features such as SCTP, VRF, or UDP GRO may skip or fail depending on kernel configuration.

## Test/Build Signals
Each subtest prints `PASS`, `FAIL`, `SKIP`, or `TAINT` messages. Final status is `ret`; any protocol mismatch, counter mismatch, file mismatch, or taint after selected stress tests makes the script fail.
