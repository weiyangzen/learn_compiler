# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_vlan.sh

## Purpose
Tests non-GRE mirroring of plain and tagged VLAN traffic in the base mirror topology.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_vlan`, `test_tagged_vlan`
- functions: `setup_prepare`, `cleanup`, `test_vlan_dir`, `test_vlan`, `test_tagged_vlan_dir`, `test_tagged_vlan`

## Control Flow
Setup creates H1/H2/H3 and VLAN state, installs mirror filters to the analyzer device, runs untagged/tagged VLAN direction tests, and cleans VLANs plus topology.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
