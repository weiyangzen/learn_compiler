# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/tc_police_occ.sh

## Purpose
This selftest verifies reference counting of shared mlxsw tc policers by observing devlink global policer occupancy.

## Important APIs/Data Structures
`tc_police_occ_get` reads `global_policers single_rate_policers` occupancy. `tc_police_occ_test` installs and deletes flower rules with police actions, including shared `index 10` reuse.

## Control Flow
Setup initializes one host and one switch port with clsact. The test records baseline occupancy, adds a police action and expects occupancy plus one, deletes it and expects baseline, then adds two filters sharing one indexed policer and validates occupancy remains plus one until the final reference is deleted.

## Dependencies
It sources forwarding `lib.sh` and `devlink_lib.sh`. It requires tc police offload and devlink policer resource occupancy.

## Integration Points
The test ties tc action lifetime to devlink resource accounting to detect leaks or premature frees.

## Risks
Existing policer occupancy must be stable while the test runs. A failure between shared-rule operations can leave indexed policers until cleanup.

## Test/Build Signals
The important signals are exact occupancy values after each add/delete and final `log_test "tc police occupancy"`.
