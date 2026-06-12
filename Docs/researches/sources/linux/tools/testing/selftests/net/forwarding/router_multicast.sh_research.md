# Research: sources/linux/tools/testing/selftests/net/forwarding/router_multicast.sh

## Purpose
This selftest validates IPv4 and IPv6 multicast routing behavior across a three-port router. It covers multicast forwarding, reverse-path filtering behavior, and unresolved multicast handling.

## Important APIs/Data Structures
`ALL_TESTS` includes `mcast_v4`, `mcast_v6`, `rpf_v4`, `rpf_v6`, `unres_v4`, and `unres_v6`. The topology uses three host VRFs and three router ports. It creates multicast source/group entries through `create_mcast_sg` and `delete_mcast_sg`, and uses ingress tc flower filters to count received multicast packets.

## Control Flow
Setup creates routed IPv4/IPv6 subnets and ingress qdiscs. The multicast tests install multicast routes/groups, generate multicast traffic with mausezahn, check receipt on expected hosts, delete state, and verify packets stop. RPF and unresolved tests add filters on hosts and router ports to verify acceptance or drops for invalid/unresolved paths.

## Dependencies
It sources `lib.sh` and `tc_common.sh`, and depends on multicast route tooling from the selftest helpers, mausezahn, `tc flower`, VRFs, IPv4/IPv6 forwarding, and counter polling.

## Integration Points
The file exercises multicast forwarding control plane state against tc-observed datapath results. It integrates route/group programming, RPF enforcement, unresolved multicast queues, and per-interface ingress accounting.

## Risks
Multicast state can be asynchronous, especially unresolved entries and route deletion. Packet counters may see duplicates or delays on some drivers. IPv6 multicast MAC mapping and hop-limit details must match generated packet fields exactly.

## Test/Build Signals
Signals are tc packet counter checks and `log_test` results for each multicast scenario. This is a runtime-only shell selftest with final status in `EXIT_STATUS`.
