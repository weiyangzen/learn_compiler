# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_bound.sh

## Purpose
Tests mirroring to GRE/IP6GRE tunnel devices whose underlay lookup is bound to a dedicated VRF, validating mirrored traffic across explicit overlay/underlay separation.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_gretap`, `test_ip6gretap`
- functions: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `h3_create`, `h3_destroy`, `switch_create`, `switch_destroy`, `setup_prepare`, `cleanup`, `test_gretap`, `test_ip6gretap`

## Control Flow
The script creates H1/H2/H3 and switch state manually, including VRF-bound `gt4`/`gt6` tunnels and matching H3 tunnel receivers, then runs gretap and ip6gretap mirror tests before destroying tunnels and VRFs.

## Dependencies
- sources `lib.sh`, `mirror_lib.sh`, `mirror_gre_lib.sh`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `tunnel_`

## Integration Points
Integrates with `mirror_lib.sh`, `mirror_gre_lib.sh`, `mirror_topo_lib.sh`, and/or `mirror_gre_topo_lib.sh` to share topology and packet-counter logic.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
