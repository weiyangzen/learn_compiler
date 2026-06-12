# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/tc_police_scale.sh

## Purpose
This Spectrum-1 wrapper sets target counts for the shared tc police scale test.

## Important APIs/Data Structures
It sources `../tc_police_scale.sh` and defines `tc_police_get_target(should_fail)` based on devlink policer resource capacity.

## Control Flow
The scale harness obtains the target, then parent code creates flower rules with police actions and checks how many are offloaded.

## Dependencies
It depends on parent tc police scale logic, devlink resource helpers, and tc police offload.

## Integration Points
This is the Spectrum-1 target adapter for the common police scale module.

## Risks
The wrapper assumes one generated police action consumes one policer resource. Shared or changed policer accounting would alter expectations.

## Test/Build Signals
Signals are successful offload at target and expected insertion failure at target plus one.
