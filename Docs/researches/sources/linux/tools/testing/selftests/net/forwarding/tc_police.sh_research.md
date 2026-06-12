# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_police.sh

## Purpose
This selftest validates the tc `police` action for byte rate, packet rate, shared policer indexes, mirror-after-police behavior, and MTU policing. It checks both ingress and egress directions on a routed topology.

## Important APIs/Data Structures
`ALL_TESTS` includes RX/TX policing, shared policing, mirror policing, PPS policing, and MTU policing. The topology uses three host VRFs and a three-port router with clsact on router and receiver interfaces. Helpers such as `police_common_test`, `police_shared_common_test`, `police_mirror_common_test`, `police_pps_common_test`, and `police_mtu_common_test` perform measurements.

## Control Flow
Setup creates routes, router addresses, qdiscs, and forwarding. Each test installs a police rule at a selected locus, sends mausezahn traffic, samples receiver counters over time, and verifies expected byte or packet rates. Mirror tests also check mirrored traffic to H3, while MTU tests compare allowed and over-MTU packet counters.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, and requires `tc flower`, police action, mirred action, mausezahn, VRFs, routing, and counter helpers.

## Integration Points
The file integrates tc policing with routed forwarding and receiver-side accounting. It covers shared action indexes and action chaining, which are important tc action lifetime and binding paths.

## Risks
Rate checks depend on timing and sender throughput, with a +/-10 percent window. Shared policer behavior depends on action index reuse semantics. MTU policing depends on exact packet sizes and header overhead assumptions.

## Test/Build Signals
Signals are rate calculations, counter checks, and `log_test` entries for each police scenario. The script is runtime-only and exits via kselftest status.
