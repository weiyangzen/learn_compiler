# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/hw_stats_l3.sh

## Purpose
Minimal test that verifies L3 hardware statistics monitor behavior on an mlxsw no-cable netdev.

## Important APIs and Data Structures
Uses `swp=$NETIF_NO_CABLE` and a single `l3_monitor_test` wrapper around `hw_stats_monitor_test`, passing address-add and address-del commands as the monitored transition.

## Control Flow
The script waits for setup, runs the monitor helper, and relies on the generic library to validate that enabling an L3 address causes the expected hardware stats monitor signal. Cleanup only calls `pre_cleanup`.

## Dependencies
Sources `lib.sh`; depends on `NETIF_NO_CABLE`, `hw_stats_monitor_test`, and `ip addr` commands.

## Integration Points
Connects mlxsw L3 RIF creation/removal to the generic hardware statistics monitor selftest surface.

## Risks
Because it uses a no-cable interface, environment selection of `NETIF_NO_CABLE` is critical. The behavior is delegated almost entirely to `hw_stats_monitor_test`, so local diagnostics are sparse.

## Test/Build Signals
Pass is the generic monitor helper succeeding for `l3`. `NUM_NETIFS=0`; runtime-only.
