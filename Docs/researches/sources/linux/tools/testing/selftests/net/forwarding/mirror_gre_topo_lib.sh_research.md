# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_gre_topo_lib.sh

## Purpose
Adds GRE and IP6GRE analyzer tunnels to the base mirror topology, creating H3 tunnel receivers and switch-side tunnel transmitters for mirred tunnel destinations.

## Important APIs/Data Structures
- functions: `mirror_gre_topo_h3_create`, `mirror_gre_topo_h3_destroy`, `mirror_gre_topo_switch_create`, `mirror_gre_topo_switch_destroy`, `mirror_gre_topo_create`, `mirror_gre_topo_destroy`

## Control Flow
The create path calls base topology helpers, then creates `gt4`/`gt6` switch tunnels and matching `h3-gt4`/`h3-gt6` receiver tunnels. Destroy removes tunnel devices before base topology teardown.

## Dependencies
- sources `"$net_forwarding_dir/mirror_topo_lib.sh"`
- uses command/helper families `ip`, `tunnel_`

## Integration Points
Used by most `mirror_gre*.sh` scenario files as their topology constructor.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
