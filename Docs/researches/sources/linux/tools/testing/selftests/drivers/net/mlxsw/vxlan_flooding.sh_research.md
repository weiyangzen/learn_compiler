# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/vxlan_flooding.sh

## Purpose
This IPv4 VXLAN flooding selftest verifies that unknown-unicast flooding over VXLAN remotes is correctly offloaded and delivered.

## Important APIs/Data Structures
`ALL_TESTS` contains `flooding_test` with four netifs. Helpers create host, switch, router endpoints, VXLAN remote entries, tc filters, and packet counter checks.

## Control Flow
Setup creates the host/switch/router topology. The test adds remote flood destinations, installs tc filters, sends unknown-unicast traffic, checks counters for expected flooded copies, removes filters and remotes, and cleans up.

## Dependencies
It sources forwarding `tc_common.sh` and `lib.sh`. It relies on VXLAN, bridge FDB flooding, routes, tc counters, and mlxsw data-plane offload.

## Integration Points
The file integrates control-plane VXLAN flood-list programming with data-plane validation through tc filter counters.

## Risks
Counter timing and route readiness can affect checks. Background traffic can perturb tc counters if filters are too broad.

## Test/Build Signals
The main signal is `flooding_test` passing after expected packet counters are observed.
