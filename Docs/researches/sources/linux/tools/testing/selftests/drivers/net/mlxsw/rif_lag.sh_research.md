# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/rif_lag.sh

## Purpose
Tests RIF resource lifecycle for IP addresses on LAG devices in mlxsw.

## Important APIs and Data Structures
Creates two LACP teams, enslaves one port to each, and defines tests for LAG RIF add, port deslavement, port re-enslavement, and address-on-port transition. RIF accounting uses `devlink_resource_occ_get rifs`.

## Control Flow
Setup builds `lag1`/`lag2` and enslaves physical ports. Tests add an address to `lag1`, verify one RIF, remove `swp1` from the LAG and expect the LAG RIF to drop, re-add the port and expect it back, then add an address to `swp1` while LAGged and verify it becomes a port RIF only after deslavement.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; requires teamd, `team_create`, `__addr_add_del`, `setup_wait_dev`, and devlink resource helpers.

## Integration Points
Integrates LAG membership state with mlxsw router interface creation and migration.

## Risks
The test sequence is stateful and depends on previous tests restoring membership. RIF updates are asynchronous and use sleeps. Team/LACP setup can fail outside suitable hardware environments.

## Test/Build Signals
Pass criteria are exact RIF occupancy deltas. Requires two interfaces and teamd.
