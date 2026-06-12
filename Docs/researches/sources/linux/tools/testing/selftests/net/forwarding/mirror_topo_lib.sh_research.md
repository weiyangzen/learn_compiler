# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_topo_lib.sh

## Purpose
Builds the base three-host mirror topology with H1/H2 traffic endpoints, H3 analyzer endpoint, and a switch bridge/port arrangement.

## Important APIs/Data Structures
- functions: `mirror_topo_h1_create`, `mirror_topo_h1_destroy`, `mirror_topo_h2_create`, `mirror_topo_h2_destroy`, `mirror_topo_h3_create`, `mirror_topo_h3_destroy`, `mirror_topo_switch_create`, `mirror_topo_switch_destroy`, `mirror_topo_create`, `mirror_topo_destroy`

## Control Flow
Callers invoke `mirror_topo_create`, which creates H1, H2, H3, and switch state in order; `mirror_topo_destroy` unwinds switch then hosts. Individual helpers own simple host addressing and bridge membership setup.

## Dependencies
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `simple_if_`

## Integration Points
Used directly by VLAN mirror tests and indirectly by GRE topology helpers.

## Risks
Mirroring tests are sensitive to offload support, neighbor resolution, bridge/VLAN state, STP state, LAG member selection, route/nexthop availability, and packet counter timing.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
