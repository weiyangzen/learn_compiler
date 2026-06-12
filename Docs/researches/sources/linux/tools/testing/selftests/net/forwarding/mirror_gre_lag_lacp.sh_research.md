# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_lag_lacp.sh

## Purpose
Tests gretap mirroring over LACP-style team devices on both switch and analyzer sides, including member failover and analyzer team recreation.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_mirror_gretap_first`, `test_mirror_gretap_second`
- functions: `vlan_host_create`, `vlan_host_destroy`, `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `h3_create_team`, `h3_destroy_team`, `h3_create`, `h3_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `test_lag_slave`, `test_mirror_gretap_first`, `test_mirror_gretap_second`

## Control Flow
The script creates VLAN host VRFs, two team/LAG devices, GRE tunnel endpoints, and bridge routing. Tests exercise mirroring through first and second LAG members and verify behavior after analyzer team changes.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`
- uses command/helper families `ip`, `tc`, `vlan_`, `vrf_`, `simple_if_`, `tunnel_`, `team_`

## Integration Points
Uses local team setup plus generic mirror assertions; depends on LACP/team support and ARP reachability.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
