# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_vlan.sh

## Purpose
Tests GRE mirroring of VLAN-tagged traffic in a simple topology using GRE tunnel capture helpers.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`
- functions: `setup_prepare`, `cleanup`, `test_gretap`

## Control Flow
Setup adds VLAN state to the GRE mirror topology, runs gretap VLAN direction checks, and removes VLAN/tunnel topology state.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
