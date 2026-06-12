# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/mirror_gre_scale.sh

## Purpose
This Spectrum-1 wrapper sets GRE mirror scale targets from the devlink `span_agents` resource.

## Important APIs/Data Structures
It sources `../mirror_gre_scale.sh` and defines `mirror_gre_get_target(should_fail)` as resource size or size plus one.

## Control Flow
The Spectrum-1 resource scale harness calls the target function under each KVD profile before invoking the parent mirror GRE scale test.

## Dependencies
It depends on devlink resource helpers and the parent mirror GRE scale implementation.

## Integration Points
It connects Spectrum-1 capacity reporting to the shared scale test module.

## Risks
The wrapper assumes `span_agents` is the limiting resource. Any additional constraints must be handled in the parent implementation or the test may misclassify failures.

## Test/Build Signals
Signals are successful mirror creation at capacity and expected overflow failure at capacity plus one.
