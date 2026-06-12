# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_lib.sh

## Purpose
Extends generic mirror assertions for GRE and IP6GRE tunnel mirror destinations, including plain, VLAN-tagged, and STP-blocked cases.

## Important APIs/Data Structures
- functions: `quick_test_span_gre_dir_ips`, `fail_test_span_gre_dir_ips`, `test_span_gre_dir_ips`, `full_test_span_gre_dir_ips`, `full_test_span_gre_dir_vlan_ips`, `quick_test_span_gre_dir`, `fail_test_span_gre_dir`, `full_test_span_gre_dir`, `full_test_span_gre_dir_vlan`, `full_test_span_gre_stp_ips`, `full_test_span_gre_stp`

## Control Flow
The helpers install GRE-direction captures on the tunnel underlay, call generic mirror traffic tests for IPv4/IPv6 pairs, optionally validate VLAN encapsulation, and provide quick/fail/full variants used by many scenario scripts.

## Dependencies
- sources `"$net_forwarding_dir/mirror_lib.sh"`
- uses command/helper families `tc`, `bridge`, `vlan_`

## Integration Points
Sourced by GRE mirror scenarios after `mirror_lib.sh`; it standardizes expectations for `gretap` and `ip6gretap` tunnel tests.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
