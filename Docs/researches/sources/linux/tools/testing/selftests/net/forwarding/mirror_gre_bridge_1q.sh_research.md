# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q.sh

## Purpose
Tests GRE/IP6GRE mirroring from a VLAN-aware bridge topology with VLAN 555 analyzer traffic.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`
- functions: `setup_prepare`, `cleanup`, `test_gretap`, `test_ip6gretap`

## Control Flow
Setup builds the GRE mirror topology, enables VLAN filtering/bridge VLAN membership, runs gretap and ip6gretap mirror tests, then removes VLAN and bridge state.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
