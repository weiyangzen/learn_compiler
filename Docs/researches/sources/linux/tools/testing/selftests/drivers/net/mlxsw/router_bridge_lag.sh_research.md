# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/router_bridge_lag.sh

## Purpose
mlxsw-specific wrapper around the generic router/bridge/LAG forwarding test that begins from a clean devlink reload and enslaves hosts in a defined order.

## Important APIs and Data Structures
Defines `ALL_TESTS` for devlink reload, host enslavement helpers, switch-port enslavement helpers inherited from the generic script, wait, and IPv4/IPv6 ping tests. Local helpers call `config_enslave` for H1-H4.

## Control Flow
The local script first provides `config_devlink_reload` and host enslavement functions, sets `EXTRA_SOURCE` to include `devlink_lib.sh`, then sources the generic `router_bridge_lag.sh`, which supplies the topology and remaining tests.

## Dependencies
Depends on `$lib_dir/router_bridge_lag.sh`, `devlink_reload`, and generic forwarding/LAG helpers from the sourced script.

## Integration Points
Integrates mlxsw devlink reload behavior with the shared router/bridge/LAG scenario to ensure configuration works from clean hardware state.

## Risks
Most behavior is delegated to the generic sourced file, so local report scope is the wrapper contract. Reload is disruptive and must occur before enslavement. Function names must match those expected by the generic harness.

## Test/Build Signals
Pass signals come from the sourced test: configuration steps, wait, and IPv4/IPv6 pings. Requires the generic router_bridge_lag dependencies and mlxsw devlink reload support.
