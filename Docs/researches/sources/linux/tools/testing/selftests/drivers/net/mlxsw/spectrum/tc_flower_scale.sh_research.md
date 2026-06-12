# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/tc_flower_scale.sh

## Purpose
This Spectrum-1 wrapper provides tc flower scale targets for the shared flower scale test.

## Important APIs/Data Structures
It sources `../tc_flower_scale.sh` and defines `tc_flower_get_target(should_fail)`. The normal target is the fixed Spectrum-1 value `5631`, derived from the theoretical 6144 rules minus one 512-rule bank and one ACL catch-all rule; overflow uses `5632`.

## Control Flow
The resource scale harness calls the target function for each KVD profile, then the parent script batch-adds IPv6 flower drop rules and validates offload.

## Dependencies
It depends on parent tc flower scale functions, tc flower offload, jq, and devlink resources.

## Integration Points
This wrapper injects Spectrum-1 target sizing into the common scale framework.

## Risks
The fixed target encodes Spectrum-1 classifier assumptions. If bank reservation, catch-all usage, or per-rule resource consumption changes, the target can become stale.

## Test/Build Signals
Signals are offload count matching the target, overflow failure, and optional traffic hits on selected rules.
