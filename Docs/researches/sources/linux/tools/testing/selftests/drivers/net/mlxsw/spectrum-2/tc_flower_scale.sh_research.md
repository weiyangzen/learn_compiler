# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/tc_flower_scale.sh

## Purpose
This Spectrum-2 wrapper provides the target for the shared tc flower rule scale test.

## Important APIs/Data Structures
It sources `../tc_flower_scale.sh` and defines `tc_flower_get_target(should_fail)`. The target is derived from `counters flow` size minus current occupancy, divided by two because each rule uses packet and byte counters.

## Control Flow
The resource scale harness calls this target function, then uses the parent tc flower scale functions to install batches of offloaded IPv6 flower rules and optionally traffic-test them.

## Dependencies
It depends on the parent tc flower scale script, devlink resource helpers, tc flower offload, and jq parsing in the parent logic.

## Integration Points
This file bridges Spectrum-2 resource accounting into the common scale harness.

## Risks
Target calculation must continue to match the two-counters-per-rule accounting. Parent batch insertion can leave temporary files if interrupted before cleanup.

## Test/Build Signals
Signals are successful offload count matching target, expected overflow failure, and optional packet hit checks on selected rules.
