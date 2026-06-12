# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l3_exceptions.sh

## Purpose
Tests mlxsw devlink L3 exception traps, where packets are trapped to CPU for control-plane handling rather than dropped silently.

## Important APIs and Data Structures
Defines exception cases for MTU too small, TTL too small, multicast RPF failure, reject routes, unresolved neighbors, and IPv4/IPv6 LPM misses. It uses `trap_action_check` to assert default trap action, `devlink_trap_exception_test` for counter movement, and multicast daemon helpers `start_mcd`/`kill_mcd` for RPF setup.

## Control Flow
Setup creates the same dual-stack routed topology as the L3 drop test, starts smcrouted, then runs each exception. Tests usually install tc filters for expected ICMP or egress behavior, generate traffic that should trigger an exception, verify trap stats, and assert returned control packets or dropped multicast packets. LPM misses temporarily move router ports into a VRF without routes.

## Dependencies
Sources `lib.sh`, `tc_common.sh`, and `devlink_lib.sh`; requires `$MCD` and `$MC_CLI`. Uses `ip route unreachable`, `ip nexthop` resilient groups, `sysctl_set`, tc flower, `$MZ`, and devlink trap stat helpers.

## Integration Points
Integrates mlxsw route exceptions with Linux control-plane semantics: ICMP generation, multicast routing, unresolved neighbor resolution, and VRF route lookup misses. It verifies both trap counters and externally visible packet handling.

## Risks
The script depends on multicast daemon availability and on exact ICMP type/code behavior. Neighbor discovery can legitimately increment unresolved-neigh counters, so tests include warm-up pings to reduce false positives. VRF and sysctl restoration must succeed to avoid affecting later selftests.

## Test/Build Signals
Signals include `require_command` checks for multicast tools, trap action checks expecting `trap`, tc ingress hit counts for ICMP replies, and devlink trap packet counter deltas. It is runtime-only and needs four mlxsw-backed netdevs.
