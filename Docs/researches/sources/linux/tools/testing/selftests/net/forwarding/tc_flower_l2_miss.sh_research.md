# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_flower_l2_miss.sh

## Purpose
This selftest validates flower matching on L2 miss traffic in a bridge-like switching setup. It covers unicast miss, multicast miss, link-local multicast miss, and broadcast miss cases.

## Important APIs/Data Structures
`ALL_TESTS` lists unicast, multicast IPv4/IPv6, link-local multicast IPv4/IPv6, aggregate multicast, and broadcast tests. The topology uses two hosts, two switch ports, bridge/FDB state, and clsact/flower filters with L2 miss-related matches and counters.

## Control Flow
Setup creates the switching topology. Tests program filters for expected miss categories, send packets to unknown unicast, multicast, link-local multicast, or broadcast destinations, and use tc counters to verify the miss path. Common multicast helpers cover IPv4 and IPv6 address variants.

## Dependencies
It sources `lib.sh` and `tc_common.sh`, and requires bridge/FDB operations, `tc flower`, mausezahn, and counter polling helpers.

## Integration Points
The file integrates bridge forwarding/FDB miss behavior with flower classifier metadata. It is useful for validating switchdev traps or software bridge miss classification.

## Risks
Bridge FDB learning can change whether traffic is a miss; tests must control learned state carefully. Multicast and broadcast replication can affect counters. Hardware offload may expose different miss reporting behavior.

## Test/Build Signals
Signals are counter checks for each L2 miss category and final `EXIT_STATUS`. No compile step is involved.
