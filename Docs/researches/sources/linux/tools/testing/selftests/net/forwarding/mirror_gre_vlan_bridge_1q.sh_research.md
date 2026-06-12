# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_vlan_bridge_1q.sh

## Purpose
Tests GRE/IP6GRE mirroring of VLAN-aware bridge traffic across edge cases: VLAN match, forbidden CPU/egress VLANs, untagged egress, FDB roaming, and STP blocking.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`, `test_gretap_forbidden_cpu`, `test_ip6gretap_forbidden_cpu`, `test_gretap_forbidden_egress`, `test_ip6gretap_forbidden_egress`, `test_gretap_untagged_egress`, `test_ip6gretap_untagged_egress`, `test_gretap_fdb_roaming`, `test_ip6gretap_fdb_roaming`, `test_gretap_stp`, `test_ip6gretap_stp`
- functions: `h3_addr_add_del`, `setup_prepare`, `cleanup`, `test_vlan_match`, `test_gretap`, `test_ip6gretap`, `test_span_gre_forbidden_cpu`, `test_gretap_forbidden_cpu`, `test_ip6gretap_forbidden_cpu`, `test_span_gre_forbidden_egress`, `test_gretap_forbidden_egress`, `test_ip6gretap_forbidden_egress`, `test_span_gre_untagged_egress`, `test_gretap_untagged_egress`, `test_ip6gretap_untagged_egress`, `test_span_gre_fdb_roaming`, `test_gretap_fdb_roaming`, `test_ip6gretap_fdb_roaming`

## Control Flow
Setup creates VLAN 555 on H3 and bridge state, configures address placement, then each subtest changes bridge VLAN membership or FDB/STP state, sends mirrored traffic, verifies expected capture or failure, and restores state for the next test.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
