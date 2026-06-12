# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre.sh

## Purpose
Tests basic mirroring to GRE and IP6GRE gretap tunnels, including MAC-level matching and simultaneous mirror sessions.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`, `test_gretap_mac`, `test_ip6gretap_mac`, `test_two_spans`
- functions: `setup_prepare`, `cleanup`, `test_span_gre_mac`, `test_two_spans`, `test_gretap`, `test_ip6gretap`, `test_gretap_mac`, `test_ip6gretap_mac`

## Control Flow
Setup creates the GRE mirror topology, installs mirror actions toward `gt4` or `gt6`, runs direction/MAC tests with capture counters, verifies two active SPAN sessions, and cleans the topology.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
