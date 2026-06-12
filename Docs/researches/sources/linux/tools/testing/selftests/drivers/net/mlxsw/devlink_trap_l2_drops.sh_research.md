# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l2_drops.sh

## Purpose
Validates mlxsw devlink L2 drop traps by forcing bridge-layer forwarding failures and checking that the expected trap counters and groups move only when the packet should be dropped.

## Important APIs and Data Structures
Defines `ALL_TESTS` for multicast source MAC, VLAN tag mismatch, ingress VLAN filtering, STP filtering, empty flood lists, loopback filtering, and locked-port cases. Topology helpers create two hosts and a VLAN-aware bridge over two switch ports. Trap assertions use `devlink_trap_drop_test`, `devlink_trap_action_set`, `devlink_trap_stats_idle_test`, `devlink_trap_group_get`, `devlink_trap_group_stats_idle_test`, and `devlink_trap_drop_cleanup`; packet observation uses `tc filter` handles and `tc_check_packets`.

## Control Flow
`setup_prepare` maps four `NETIFS`, prepares VRFs, initializes hosts, creates `br0`, enslaves switch ports, and installs `clsact` on the egress port. Each test programs a failing bridge condition, sends continuous mausezahn traffic, verifies the relevant drop trap, then changes the configuration to a forwarding condition and confirms trap stats stay idle. `cleanup` removes qdiscs, bridge state, hosts, and VRFs through the exit trap.

## Dependencies
Sources `tc_common.sh`, `lib.sh`, and `devlink_lib.sh` from the forwarding selftest library. Runtime tools include `ip`, `bridge`, `tc`, mausezahn via `$MZ`, devlink trap commands, and helper APIs such as `mac_get`, `simple_if_init`, `vrf_prepare`, and `pre_cleanup`.

## Integration Points
Exercises mlxsw bridge offload, devlink trap registration, trap group accounting, locked bridge ports, VLAN membership programming, and hardware tc flower counters. It is a regression guard for switchdev bridge behavior feeding devlink L2 drop traps.

## Risks
The tests depend on exact trap names and default actions. Continuous background traffic must be killed reliably or later cases inherit noise. Bridge FDB, VLAN, flood, and locked-port state is mutated in-place, so cleanup ordering matters. Timing-sensitive checks can be flaky if trap stats lag hardware events.

## Test/Build Signals
A successful run reaches `tests_run` and exits with `$EXIT_STATUS` after `setup_wait`. Failures are signaled by `check_err`/`check_fail` around trap counters and tc packet counts. No compile step is involved; it requires an mlxsw devlink-capable environment with four netdevs.
