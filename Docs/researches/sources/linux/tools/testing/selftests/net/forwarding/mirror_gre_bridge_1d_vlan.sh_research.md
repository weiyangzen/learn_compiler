# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d_vlan.sh

## Purpose
Tests GRE/IP6GRE mirroring when VLAN devices sit on a VLAN-unaware bridge path, including VLAN match and STP behavior.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`, `test_gretap_stp`, `test_ip6gretap_stp`
- functions: `setup_prepare`, `cleanup`, `test_vlan_match`, `test_gretap`, `test_ip6gretap`, `test_gretap_stp`, `test_ip6gretap_stp`

## Control Flow
Setup adds VLAN 555 on H3 and the switch analyzer path, runs VLAN match checks, GRE/IP6GRE mirror checks, then changes STP state for blocked-port assertions before cleanup.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
