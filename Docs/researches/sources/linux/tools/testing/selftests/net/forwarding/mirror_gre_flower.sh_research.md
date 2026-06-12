# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_flower.sh

## Purpose
Tests GRE/IP6GRE mirroring selected by `tc flower` ACL matches rather than broad matchall-style filters, including positive and negative ACL cases.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`
- functions: `setup_prepare`, `cleanup`, `test_span_gre_dir_acl`, `fail_test_span_gre_dir_acl`, `full_test_span_gre_dir_acl`, `test_gretap`, `test_ip6gretap`

## Control Flow
Setup creates the GRE mirror topology; helpers install flower filters for selected traffic, run full direction tests where ACLs should match, run fail tests where they should not, and clean filters.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
