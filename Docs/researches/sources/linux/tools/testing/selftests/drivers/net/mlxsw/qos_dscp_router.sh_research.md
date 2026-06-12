# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_router.sh

## Purpose
Tests DSCP prioritization and rewrite in routed mlxsw forwarding, including kernel `ip_forward_update_priority` and tc pedit interactions.

## Important APIs and Data Structures
Important helpers include `reprioritize`, `zero`, `three`, `dscp_ping_test`, `__test_update`, `test_update`, `test_no_update`, `test_pedit_norewrite`, and `test_dscp_leftover`. Switch ports are routed and configured with DSCP APP maps 0..7.

## Control Flow
Setup enables `net.ipv4.ip_forward_update_priority`, creates two routed subnets, installs DSCP capture filters, and programs DCB maps. Tests send ICMP for each priority, compute expected egress DSCP through a reprioritization function, then compare capture counters on both hosts. Special tests disable rewrite after pedit and verify DSCP map cleanup after deleting the last APP rule.

## Dependencies
Sources `lib.sh`; uses sysctl, `dcb app`, tc pedit/skbedit, DSCP capture helpers, VRFs, and ping.

## Integration Points
Connects Linux route priority policy, mlxsw DSCP rewrite, DCB APP state, and tc packet editing.

## Risks
Expected reprioritization mirrors `rt_tos2priority`; kernel behavior changes would require updates. Capture counts are exact and can be noisy. APP deletion/restoration must be correct to avoid polluting subsequent cases.

## Test/Build Signals
Signals are exact DSCP bucket deltas across all priorities and passing pings. Requires four interfaces.
