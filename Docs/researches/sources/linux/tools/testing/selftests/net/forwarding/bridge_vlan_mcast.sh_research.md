# Research: sources/linux/tools/testing/selftests/net/forwarding/bridge_vlan_mcast.sh

## Purpose
This selftest validates per-VLAN multicast snooping controls on a VLAN-filtering bridge. It checks global VLAN multicast options, tagged IGMP/MLD query generation, membership aging, router-port flooding, disabling behavior, and multicast context toggling.

## Important APIs and Data Structures
The script enables `mcast_vlan_snooping 1` on `br0` with VLANs 10 and 11. Tests include `vlmc_control_test`, `vlmc_querier_test`, version and timer tests, `vlmc_router_port_test`, `vlmc_filtering_test`, and `vlmc_mcast_toggle_test`. Important helpers are `vlmc_v2join_test`, `vlmc_query_cnt_xstats`, `vlmc_query_cnt_setup`, `vlmc_query_cnt_cleanup`, and `vlmc_check_query`.

## Control Flow
Setup creates VLAN subinterfaces on both hosts, attaches switch ports to a VLAN-aware bridge, adds `clsact` qdiscs, and enables per-VLAN multicast snooping. Control tests inspect `bridge -j vlan global show`, join multicast groups on `h2.10`, and verify MDB creation or suppression. Querier and interval tests install `tc flower` rules for tagged IGMP/MLD query frames, enable bridge multicast stats, and compare `tc` counters with bridge xstats. Router-port tests configure `mcast_router` on VLANs and verify unknown multicast floods only to router ports. Filtering and toggle tests validate cleanup of per-port contexts.

## Dependencies
It sources `lib.sh`, uses `tc_common` helpers indirectly through `lib.sh`, and requires `bridge vlan global`, `jq`, `tc flower`, bridge multicast xstats, VLAN devices, and mausezahn.

## Integration Points
It exercises bridge VLAN multicast UAPI and datapath integration with MDB learning, query transmission, and per-port/per-VLAN multicast contexts.

## Risks
Many assertions depend on exact default timer values and JSON field names. Query timing is sleep-based, and counter comparisons can fail under delayed packet processing.

## Test/Build Signals
Passing indicates per-VLAN multicast snooping controls, stats, query generation, membership aging, and router-port forwarding behave as expected.
