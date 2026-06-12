# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/port_scale.sh

## Purpose
Helper for physical port resource scale tests that split all splittable mlxsw ports and compare occupancy to an expected maximum.

## Important APIs and Data Structures
Defines `PORT_NUM_NETIFS=0`, global array `unsplit`, `split_all_ports`, `port_test`, `port_setup_prepare`, and `port_cleanup`. It reads splittable ports from `devlink -j port show` and physical port occupancy from `devlink -j resource show`.

## Control Flow
A harness calls `port_test max_ports should_fail`. The helper splits each splittable netdev into its lane count, records the generated base port names for cleanup, then checks the `physical_ports` resource occupancy. Cleanup unsplits recorded ports.

## Dependencies
Uses `devlink port split/unsplit`, `jq`, `$DEVLINK_DEV`, and `check_err_fail` from the selftest framework.

## Integration Points
Integrates mlxsw port splitting with devlink physical port resource accounting.

## Risks
The `should_fail` argument is accepted by `split_all_ports` but not applied there, so unexpected split failures may be reported as normal check errors. Unsplit naming assumes `${netdev}s0`. Port split operations are disruptive.

## Test/Build Signals
Pass means physical port occupancy equals caller-supplied maximum or failure matches expected. Included by resource scale harnesses.
