# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_changes.sh

## Purpose
Tests mirror-to-GRE behavior across dynamic tunnel and route changes: TTL changes, tunnel link state, egress state, remote IP changes, tunnel deletion, and route deletion.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_ttl`, `test_tun_up`, `test_egress_up`, `test_remote_ip`, `test_tun_del`, `test_route_del`
- functions: `setup_prepare`, `cleanup`, `test_span_gre_ttl`, `test_span_gre_tun_up`, `test_span_gre_egress_up`, `test_span_gre_remote_ip`, `test_span_gre_tun_del`, `test_span_gre_route_del`, `test_ttl`, `test_tun_up`, `test_egress_up`, `test_remote_ip`, `test_tun_del`, `test_route_del`

## Control Flow
Each subtest installs a GRE mirror action, verifies baseline capture, mutates one tunnel or route attribute, checks expected success/failure, restores state where needed, and removes filters.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_gre_topo_lib.sh`
- uses command/helper families `ip`, `tc`, `vrf_`, `tunnel_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
