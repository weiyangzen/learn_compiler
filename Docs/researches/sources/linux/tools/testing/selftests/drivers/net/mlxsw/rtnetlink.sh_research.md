# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rtnetlink.sh

## Purpose
This shell selftest exercises mlxsw rtnetlink interactions around RIF creation, bridge and VLAN lifetime, LAG membership, neighbor and nexthop offload, locked bridge ports, and devlink reload recovery. It is aimed at catching invalid configuration acceptance, valid configuration rejection, reference leaks, and warning-producing teardown paths.

## Important APIs/Data Structures
The main test registry is `ALL_TESTS`, with two required netifs in `NUM_NETIFS`. Test helpers come from `lib.sh` and `devlink_lib.sh`, including `check_err`, `check_fail`, `log_test`, `setup_wait`, `pre_cleanup`, `mac_get`, and `devlink_reload`. The script drives kernel networking state through `ip link`, `ip address`, `bridge vlan/fdb`, `ip neigh`, `ip nexthop`, and routes.

## Control Flow
`setup_prepare` maps `swp1` and `swp2` from `NETIFS` and brings them up. Each test creates a narrow topology, validates one behavior, logs the result, and tears it down. The later nexthop tests build from simple offload checks into object, group, resilient bucket, blackhole, and route integration scenarios. `cleanup` brings ports down after framework cleanup.

## Dependencies
The file depends on forwarding selftest libraries and kernel support for bridge, VLAN, VRF, LAG, nexthop objects, devlink reload, and mlxsw offload extack behavior.

## Integration Points
It integrates with kselftest through `tests_run` at the end of the sourced library flow and with devlink by forcing reload after reference-sensitive operations. It also checks offload indications through route, neighbor, FDB, and nexthop output.

## Risks
The script mutates many global network objects and relies on cleanup ordering. Failures before teardown can leave bridges, VLANs, LAGs, or nexthop objects behind unless the trap and framework cleanup run. Timing-sensitive offload indication checks can be affected by slow hardware.

## Test/Build Signals
Pass/fail is reported through `log_test` and final `EXIT_STATUS`. Useful signals are unexpected command success or failure, missing offload flags, missing mlxsw extack text, and traces after devlink reload.
