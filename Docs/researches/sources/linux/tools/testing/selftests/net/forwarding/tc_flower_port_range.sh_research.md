# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_flower_port_range.sh

## Purpose
This selftest validates flower matching on TCP/UDP source and destination port ranges for IPv4 and IPv6. It also checks a drop case for matched IPv4 UDP port ranges.

## Important APIs/Data Structures
`ALL_TESTS` includes IPv4 UDP/TCP, IPv6 UDP/TCP, and IPv4 UDP drop tests. The helper `__test_port_range` installs filters for range boundaries, sends generated packets over selected protocols and address families, and validates filter hits.

## Control Flow
Setup creates host and switch interfaces. Each public test calls `__test_port_range` with family/protocol parameters. The helper programs tc flower rules with port range keys, generates packets with mausezahn, checks expected counters, and removes filters. The drop variant verifies traffic is denied when range matches.

## Dependencies
It sources `lib.sh` and `tc_common.sh`. Dependencies include `tc flower` port range support, mausezahn, IPv4/IPv6 networking, and packet counter helpers.

## Integration Points
The file connects transport-layer packet generation to flower range matching and action behavior. It tests parser/control-plane support for range syntax and datapath match execution.

## Risks
Port range support may vary by kernel, iproute2, or offload driver. Boundary values are easy to mis-specify, so packet generation and filter ranges must stay aligned. Drop tests can be affected by unrelated forwarding rules.

## Test/Build Signals
Signals are tc counter assertions and logged pass/fail results for each family/protocol case. There is no build phase.
