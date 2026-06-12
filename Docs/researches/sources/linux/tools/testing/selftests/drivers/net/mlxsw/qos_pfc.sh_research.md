# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_pfc.sh

## Purpose
End-to-end PFC losslessness test that sends a large priority-1 burst through a topology designed to pause an intermediate port and avoid packet loss.

## Important APIs and Data Structures
Defines buffer size constants, host VLAN helpers, detailed `switch_create` configuring six devlink pools, four switch ports, ETS qdiscs, PFC on priority 1, bridge domains, and a shaped egress. `test_qos_pfc` compares ingress and egress priority counters.

## Control Flow
Setup creates H1/H2 VLAN 111, configures overflow and PFC pools, enables PFC on `swp3`/`swp4`, shapes `swp2`, and builds two bridges. The test sends a 10 MB-equivalent burst of 8 KB VLAN-priority packets and checks that bytes received at `swp1` match bytes transmitted at `swp2`.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; uses `dcb buffer`, `dcb pfc`, tc ETS/TBF, devlink pool threshold helpers, `ethtool` lane query, mausezahn, and `bail_on_lldpad`.

## Integration Points
Integrates mlxsw PFC headroom, pool sizing, ETS scheduling, VLAN priority mapping, and lossless forwarding behavior.

## Risks
Highly hardware- and timing-sensitive. Lane count affects headroom sizing for 8-lane ports. Cleanup must restore many devlink, DCB, qdisc, VLAN, and bridge settings in reverse order.

## Test/Build Signals
Pass is ingress byte count within 95-105% of expected burst size and exact egress byte equality. Requires six interfaces, DCB/PFC support, and stable high-MTU links.
