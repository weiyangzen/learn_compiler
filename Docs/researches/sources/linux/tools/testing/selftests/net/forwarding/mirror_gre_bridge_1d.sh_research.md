# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d.sh

## Purpose
Tests GRE/IP6GRE mirroring from an 802.1D-style VLAN-unaware bridge topology.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`
- functions: `setup_prepare`, `cleanup`, `test_gretap`, `test_ip6gretap`

## Control Flow
Setup creates the GRE mirror topology with a bridge arrangement, runs gretap/ip6gretap full mirror direction tests, and tears down bridge and tunnel state.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
