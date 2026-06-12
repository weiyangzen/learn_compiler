# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/vxlan_flooding_ipv6.sh

## Purpose
This Spectrum-1 IPv6 VXLAN flooding test checks that unknown-unicast flooding through VXLAN remotes is programmed and observed correctly.

## Important APIs/Data Structures
The test has `ALL_TESTS="flooding_test"` and `NUM_NETIFS=4`. Helper functions create one host, switch setup, two router endpoints, VXLAN remote entries, tc filters, and packet checks.

## Control Flow
Setup creates topology and routes, `flooding_remotes_add` installs remote flood destinations, `flooding_filters_add` installs counters, `flooding_test` sends traffic, and `flooding_check_packets` validates expected delivery before cleanup.

## Dependencies
It sources forwarding `tc_common.sh` and `lib.sh`. Runtime dependencies include IPv6, VXLAN, bridge FDB, tc counters, and mlxsw hardware offload.

## Integration Points
It integrates VXLAN control-plane configuration with data-plane tc counter validation for Spectrum-1.

## Risks
Neighbor/route readiness and counter update timing can cause nondeterminism. IPv6 VXLAN zero-checksum settings must match driver support.

## Test/Build Signals
The key signal is passing `flooding_test`, with expected packet counters and no cleanup failures.
