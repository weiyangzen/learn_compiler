# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_actions.sh

## Purpose
This selftest validates core tc actions including `gact`, `mirred`, `trap`, VLAN push, and mirred egress-to-ingress redirect. It checks both packet forwarding behavior and tc counters.

## Important APIs/Data Structures
`ALL_TESTS` includes gact drop/ok, mirred redirect/mirror, matchall mirroring, trap, egress-to-ingress ICMP/TCP cases, and second VLAN push cases. It uses clsact qdiscs on hosts and switch ports, `tcflags="skip_hw"` by default, and requires `ncat` for the TCP egress-to-ingress path.

## Control Flow
Setup creates two host endpoints and two switch-facing endpoints with clsact filters. Individual tests install tc filters/actions, send crafted packets or TCP traffic, check whether expected filters saw packets, then remove rules. The script first runs software-only tests, then reruns with offload flags when `tc_offload_check` succeeds.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, requires `tc` flower/matchall/actions, mausezahn, `ncat`, and optional offload support. Counter helpers are used for packet hit assertions.

## Integration Points
The file is a broad action datapath integration test: classifiers select packets, actions mutate/drop/mirror/redirect/trap them, and counters validate behavior. It also covers interaction between tc conntrack/NAT and mirred ingress redirect in the TCP case.

## Risks
Some actions are not uniformly offloadable, so offload reruns are conditional. The TCP test has process lifecycle and timing risk through `ncat`. Redirect-to-ingress paths can be sensitive to recursion and skb metadata handling.

## Test/Build Signals
Signals are tc counter checks, packet receipt checks, and `log_test` entries for each action scenario. The shell script reports through `EXIT_STATUS`.
