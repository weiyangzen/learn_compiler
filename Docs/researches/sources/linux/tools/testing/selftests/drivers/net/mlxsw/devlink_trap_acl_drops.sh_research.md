# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_acl_drops.sh

## Purpose
This mlxsw selftest validates devlink trap accounting for packets dropped by ingress and egress TC ACL actions.

## Important APIs and Data Structures
The script builds a bridge topology with two hosts and two switch ports, adds `clsact` qdiscs to both switch ports, and uses TC flower filters for pass/drop actions. Devlink validation is delegated to `devlink_trap_drop_test()` and cleanup to `devlink_trap_drop_cleanup()`.

## Control Flow
`ingress_flow_action_drop_test()` installs an egress pass counter on `swp2`, an ingress drop filter on `swp1`, sends continuous matching traffic from H1, and checks the `ingress_flow_action_drop` trap against the egress pass counter. `egress_flow_action_drop_test()` does the analogous egress-drop case on `swp2`.

## Dependencies
The test depends on mlxsw hardware with ACL drop trap support, TC flower offload/drop actions, mausezahn, bridge support, and the forwarding/devlink shell helper libraries.

## Integration Points
It ties TC ACL offload behavior to devlink trap statistics, ensuring packets dropped by hardware ACLs are reflected in the expected trap counters.

## Risks
Continuous traffic generation must be stopped by cleanup. Counter checks depend on helper-library semantics and correct filter handle/pref selection. Background matching traffic could perturb counts.

## Test and Build Signals
Success is logged for `ingress_flow_action_drop` and `egress_flow_action_drop` when devlink drop trap accounting matches observed pass counters. Final status is `$EXIT_STATUS`.
