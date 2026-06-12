# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q_lag.sh

## Purpose
Tests gretap mirroring through a VLAN-aware bridge where the analyzer egress is a LAG, including failover from first to second LAG member.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_mirror_gretap_first`, `test_mirror_gretap_second`
- functions: `vlan_host_create`, `vlan_host_destroy`, `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `h3_create`, `h3_destroy`, `h4_create`, `h4_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `test_lag_slave`, `test_mirror_gretap_first`, `test_mirror_gretap_second`

## Control Flow
The script creates VLAN-aware host VRFs, bridge VLANs, a `team` LAG, GRE tunnel state, and ARP reachability. Tests disable one LAG slave at a time and verify mirrored traffic still reaches the analyzer through the active member.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `tunnel_`, `team_`

## Integration Points
Uses `team_*` helpers, `ARPING`, and mirror GRE helpers; it owns more topology setup locally than the generic GRE mirror tests.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
